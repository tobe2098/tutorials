# Installing a local LLM chat on your Linux server (llama.cpp)

This tutorial builds `llama.cpp` and installs a small interactive chat command, `llm-chat`, that lets you pick a model and start a chat from the terminal. It works on CPU only or with an NVIDIA GPU.

## 1. Prerequisites

```bash
sudo apt update
sudo apt install git cmake build-essential jq git-lfs python3 python3-pip
git lfs install
```

`jq` is used by the chat script to read its configuration. `git-lfs` is needed to download models from Hugging Face.

## 2. Clone and build llama.cpp

Use `/opt/llm-chat` as the base directory so that the paths in the script match:

```bash
sudo mkdir -p /opt/llm-chat/models /opt/llm-chat/prompts
sudo chown -R "$USER": /opt/llm-chat
cd /opt/llm-chat
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp
```

### CPU-only build (OpenBLAS)

```bash
sudo apt install libopenblas-dev
mkdir -p build && cd build
cmake .. -DBUILD_SHARED_LIBS=OFF -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS
cmake --build . --config Release -j"$(nproc)"
```

### GPU build (NVIDIA CUDA)

1. Find your GPU and the recommended driver: `ubuntu-drivers devices`. Look up the GPU's **compute capability** on [NVIDIA's list](https://developer.nvidia.com/cuda-gpus#compute).
2. Check the [CUDA release notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html) for the newest toolkit that supports your driver.
3. Install the driver first, reboot, and **only then** install the toolkit version you chose.
4. Build with CUDA. The architecture value is the compute capability times 10 (for example, `75` for compute capability 7.5):

```bash
cd /opt/llm-chat/llama.cpp
mkdir -p build && cd build
sudo cmake .. -DBUILD_SHARED_LIBS=OFF -DGGML_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES="75" \
  -DCMAKE_CUDA_COMPILER="$(which nvcc)"
sudo cmake --build . --config Release -j"$(nproc)"
```

The chat script expects the binary at `/opt/llm-chat/llama.cpp/build/bin/llama-cli`. Check it exists after the build.

## 3. Download or convert a model

The script only lists files ending in `.gguf` or `.bin` inside `/opt/llm-chat/models`.

**Option A: convert a Hugging Face model yourself.** Clone the model with git-lfs, then convert it to GGUF:

```bash
cd /opt/llm-chat
git clone https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Llama-8B
python3 llama.cpp/convert_hf_to_gguf.py \
  --model-name DeepSeek-R1-Distill-Llama-8B \
  --outfile /opt/llm-chat/models/R1_Distill_Llama_8B.gguf \
  DeepSeek-R1-Distill-Llama-8B
```

For quantization (smaller, faster, less accurate), see the [llama.cpp quantize guide](https://github.com/ggml-org/llama.cpp/blob/master/examples/quantize/README.md) and run `llama-quantize` on the output.

**Option B: download a ready GGUF file** from Hugging Face and place it in `/opt/llm-chat/models/`.

## 4. Install the chat script

The script is `llm-chat`. Save it as `/opt/llm-chat/llm-chat` and make it executable:

```bash
sudo tee /opt/llm-chat/llm-chat > /dev/null <<'EOF'
#!/bin/bash

# Configuration variables
MODEL_DIR="/opt/llm-chat/models"
PROMPT_DIR="/opt/llm-chat/prompts"
GLOBAL_CONFIG="/opt/llm-chat/config.json"
CLI_PATH="/opt/llm-chat/llama.cpp/build/bin/llama-cli"

# Function to list available models
list_models() {
    echo "Available models:"
    ls -1 "$MODEL_DIR" | grep -E '\.bin$|\.gguf$' | nl
}

# Function to list available prompts
list_prompts() {
    echo "Available prompts:"
    ls -1 "$PROMPT_DIR" | grep -E '\.txt$|\.md$' | nl
}

# Function to list previous conversations
list_conversations() {
    local user_home="$HOME/.llm-chat/conversations"
    if [ ! -d "$user_home" ]; then
        echo "No previous conversations found."
        return 1
    fi

    echo "Previous conversations:"
    ls -1 "$user_home" | grep -E '\.json$' | sed 's/\.json$//' | nl
    return 0
}

# Function to get conversation to include
get_conversation_context() {
    local has_convs
    list_conversations
    has_convs=$?

    if [ $has_convs -eq 0 ]; then
        echo "Enter conversation number to load (or 0 for new conversation):"
        read conv_num

        if [ "$conv_num" -eq 0 ]; then
            return 1
        else
            local conv_files=($(ls -1 "$HOME/.llm-chat/conversations" | grep -E '\.json$'))
            if [ -n "${conv_files[$conv_num-1]}" ]; then
                selected_conv="$HOME/.llm-chat/conversations/${conv_files[$conv_num-1]}"
                echo "Loading conversation: ${conv_files[$conv_num-1]}"
                return 0
            else
                echo "Invalid selection."
                return 1
            fi
        fi
    fi
    return 1
}

# Function to get initial prompt
get_initial_prompt() {
    list_prompts
    echo "Enter prompt number to use (or 0 for none):"
    read prompt_num

    if [ "$prompt_num" -eq 0 ]; then
        return 1
    else
        local prompt_files=($(ls -1 "$PROMPT_DIR" | grep -E '\.txt$|\.md$'))
        if [ -n "${prompt_files[$prompt_num-1]}" ]; then
            selected_prompt="$PROMPT_DIR/${prompt_files[$prompt_num-1]}"
            echo "Using prompt: ${prompt_files[$prompt_num-1]}"
            return 0
        else
            echo "Invalid selection."
            return 1
        fi
    fi
}

load_config() {
    local model_name="$1"
    echo "$model_name"

    # Default options
    local options="--ctx_size 2048 --temp 0.7 --repeat_penalty 1.1"

    # Check for user-specific config
    if [ -f "$HOME/.llm-chat/config.json" ]; then
        echo "Loading user configuration..."
        # Check if file is valid JSON
        if jq empty "$HOME/.llm-chat/config.json" 2>/dev/null; then
            local user_opts=$(jq -r '.cli_options // empty' "$HOME/.llm-chat/config.json")
            if [ -n "$user_opts" ]; then
                options="$user_opts"
            fi

            # Check for model-specific options if model name provided
            if [ -n "$model_name" ]; then
                # Clean model name for use as key (remove special characters)
                local clean_name=$(echo "$model_name" | sed 's/\./_/g' | sed 's/-/_/g')
                # Try both original and cleaned names
                local model_opts=$(jq -r --arg name "$model_name" --arg clean "$clean_name" '.[$name] // .[$clean] // empty' "$HOME/.llm-chat/config.json")
                if [ -n "$model_opts" ]; then
                    echo "Loading model-specific configuration for $model_name..."
                    options="$options $model_opts"
                fi
            fi
        else
            echo "Warning: User config file is not valid JSON. Using defaults."
        fi
    elif [ -f "$GLOBAL_CONFIG" ]; then
        echo "Loading global configuration..."
        # Check if file is valid JSON
        if jq empty "$GLOBAL_CONFIG" 2>/dev/null; then
            local global_opts=$(jq -r '.cli_options // empty' "$GLOBAL_CONFIG")
            if [ -n "$global_opts" ]; then
                options="$global_opts"
            fi

            # Check for model-specific options in global config if model name provided
            if [ -n "$model_name" ]; then
                # Clean model name for use as key (remove special characters)
                local clean_name=$(echo "$model_name" | sed 's/\./_/g' | sed 's/-/_/g')
                # Try both original and cleaned names
                local model_opts=$(jq -r --arg name "$model_name" --arg clean "$clean_name" '.[$name] // .[$clean] // empty' "$GLOBAL_CONFIG")
                if [ -n "$model_opts" ]; then
                    echo "Loading model-specific configuration for $model_name from global config..."
                    options="$options $model_opts"
                fi
            fi
        else
            echo "Warning: Global config file is not valid JSON. Using defaults."
        fi
    fi

    echo "Using options: $options"
    cli_options="$options"
}

# Main function
main() {
    # List models
    list_models
    echo "Enter model number:"
    read model_num

    local model_files=($(ls -1 "$MODEL_DIR" | grep -E '\.bin$|\.gguf$'))
    if [ -n "${model_files[$model_num-1]}" ]; then
        selected_model="$MODEL_DIR/${model_files[$model_num-1]}"
        echo "Using model: ${model_files[$model_num-1]}"
    else
        echo "Invalid model selection."
        exit 1
    fi

    # Load configuration
    load_config "${model_files[$model_num-1]}"

    # Prepare command
    command="$CLI_PATH --model $selected_model $cli_options"

    # Run the command
    echo "Starting chat..."
    eval $command
}

# Run the main function
main
EOF
sudo chmod 755 /opt/llm-chat/llm-chat
sudo ln -sf /opt/llm-chat/llm-chat /usr/local/bin/llm-chat
```

The script's `main` loop picks a model by number, reads options from a config file, and starts `llama-cli` with them. The conversation-history and prompt-picker functions are left in the script but are not called yet. They are a starting point if you want saved conversations later.

## 5. Configuration

The script reads options from the first config it finds:

1. `~/.llm-chat/config.json` (per user)
2. `/opt/llm-chat/config.json` (global)

If neither exists, it uses `--ctx_size 2048 --temp 0.7 --repeat_penalty 1.1`.

Each config has a `cli_options` string applied to every model, plus an optional key per model file name with extra options for that model. Dots and dashes in the model name are also tried as underscores. The config used on this server:

```bash
sudo tee /opt/llm-chat/config.json > /dev/null <<'EOF'
{
  "cli_options": "--repeat_penalty 1.5 --top_p 0.9 --color --keep 0",
  "R1_Distill_Llama_8B_gguf" : "--temp 0.5 -n 128 --n-gpu-layers 6 --batch-size 128 -t 8 --temp 0.5",
  "R1_Distill_Qwen_1_5B_gguf" : "--temp 0.5 --ctx_size 4096 --flash-attn",
  "R1_Distill_Llama_8B_Q4_0_gguf": "--temp 0.5",
  "Nous_Hermes_2_Mistral_7B_DPO_Q4_0_gguf": "",
  "R1_Distill_Qwen_7B_Q4_gguf": ""
}
EOF
```

Model keys are the file name with `.` and `-` replaced by `_`, without the extension. For example, `R1_Distill_Llama_8B.gguf` uses the key `R1_Distill_Llama_8B_gguf`.

Use `--n-gpu-layers` only with the CUDA build. Lower it if you run out of GPU memory.

Validate the JSON after editing:

```bash
jq empty /opt/llm-chat/config.json && echo OK
```

## 6. Run it

```bash
llm-chat
```

Pick the model number, and the chat starts. Exit with `Ctrl+C` or `/exit`, depending on llama-cli's version.

To let other users run the chat, make the script readable and executable for them (it is already 755), and make sure they can read `/opt/llm-chat/models`.
