## How to configure Muse Glimmer 1.5 ISTA quantitization on 16GB VRAM AMD GPU
I tried this on a Linux with AMD Radeon rx9070xt with 16 GB of VRAM at 50 to 70 Tokens a second.

## Desciption
This are my personal instructions on how to run the Muse Glimmer 1.5 ISTA version on a 16 GB GPU GPU from AMD. The ISTA Institute is an Austrian (European) institute and the Muse model is from I beleave from Facebook or Meta.
The hardware was a CPU Intel core ultra with 8 p-cores and 16 e-cores and a AMD Radeon rx9070xt with 16 GB of VRAM, I beleave that the majority of things in this configuration is in the GPU VRAM, except the Vision model that is on the system RAM (but it is small) because it is used less in my case, so I beleave that this should work with any computer with low system RAM memory because it is mailly in the VRAM of the GPU (that has to be 16 GB of VRAM), but I didnt tested you a low system RAM computer (ex: 16 GB system RAM computer).

## How to download the Muse Glimmer 1.5 ISTA version model files 

```bash
mkdir -p ~/models/muse-glimmer-ISTA_2
cd ~/models/muse-glimmer-ISTA_2

# Modelo principal GSQ-RCO IQ3_XXS (ISTA-DASLab)
wget -c https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF/resolve/main/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_XXS.gguf

# Projetor de visão mmproj BF16 (ISTA-DASLab)
wget -c https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF/resolve/main/mmproj-Muse-Glimmer-1.5-30B-BF16.gguf

# (Em alternativa ao de cima, caso prefira o draft Q4_K do ISTA-DASLab:)
wget -c https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF/resolve/main/dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf

```

## Download with git clone the last version of llama.cpp from github
1. git clone  
2. Install the requirements for llama.cpp and for AMD ROCm10 GPU

## Compile llama.cpp in Linux

1. Make the cmake configurations on the llama.cpp project
2. Compile the llama.cpp
3. Test it

## Save the shell script startup file with the parameters for llama.cpp
And adapt the parameters to the reallity of your linux and specific hardware. 

```bash

# This was on a AMD Radeon RX9070xt 16 GB RAM but something very similar should work for any 16 GB VRAM GPU.
# Adjust for your llama.cpp llama-server path.
~/llama_cpp/build-rocm10/bin/llama-server \
  -m       ~/models/muse-glimmer-ISTA/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_XXS.gguf \
  --mmproj ~/models/muse-glimmer-ISTA/mmproj-Muse-Glimmer-1.5-30B-BF16.gguf \
  -md      ~/models/muse-glimmer-ISTA/dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf \
  --no-mmproj-offload \
  --alias "unsloth/Muse-Glimmer-1.5-30B-GGUF" \
  -ngl 99 \
  -ngld 99 \
  -fa on \
  -np 1 \
  -c 262144 \
  -ctk q4_0 \
  -ctv q4_0 \
  -b 2048 \
  -ub 1024 \
  -t 12 \
  -tb 22 \
  --spec-draft-n-max 15 \
  --spec-draft-n-min 1 \
  --host 127.0.0.1 \
  --port 8080 \
  --jinja \
  --reasoning-format auto \
  --chat-template-kwargs '{"reasoning_effort": "xhigh"}' \
  --spec-type draft-dflash2 \
  --spec-draft-sampling probabilistic

# -np 2 \
# --kv-unified \
  
#  --spec-draft-n-max 13 \
#  --spec-draft-n-min 1 \
  
#  -b 2048 \
#  -ub 512 \  
  
# -c 262144 \  
  
# -c 120000 \  
  
# -np 1 \ 

```

## License of this commands
MIT Open Source license

## Have fun
Best regards, <br>
Joao Carvalho
