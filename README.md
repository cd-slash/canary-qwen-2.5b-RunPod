# Canary-Qwen-2.5B Speech Recognition

A dockerized deployment of NVIDIA's Canary-Qwen-2.5B speech recognition model, featuring a Gradio interface for audio transcription and LLM-powered text analysis. Works on RunPod or locally with Docker.

[![Docker Hub](https://img.shields.io/docker/pulls/gemneye/canary-qwen-2.5b-runpod?logo=docker)](https://hub.docker.com/r/gemneye/canary-qwen-2.5b-runpod)
[![Build Status](https://github.com/sruckh/canary-qwen-2.5b-RunPod/actions/workflows/docker-build.yml/badge.svg)](https://github.com/sruckh/canary-qwen-2.5b-RunPod/actions/workflows/docker-build.yml)
[![License](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## 🎯 Overview

This container provides:
- **ASR Mode**: Speech-to-text transcription with punctuation and capitalization
- **LLM Mode**: Question-answering and analysis of transcribed text
- **Gradio Interface**: User-friendly web interface for audio upload and processing
- **RunPod Optimized**: Slim container with host-based model and dependency management

## 🚀 Quick Start

### Option 1: Local Docker (Recommended for Most Users)

#### Prerequisites
- Docker and Docker Compose installed
- (Optional) NVIDIA GPU with nvidia-docker for faster processing
- At least 20GB free disk space for model cache
- 8GB+ RAM recommended

#### Steps

1. **Clone the repository**
```bash
git clone https://github.com/sruckh/canary-qwen-2.5b-RunPod.git
cd canary-qwen-2.5b-RunPod
```

2. **Create local directories**
```bash
mkdir -p cache data logs
```

3. **Configure environment (optional)**
```bash
cp .env.example .env
# Edit .env to customize port, GPU settings, etc.
```

4. **Start the container**

**With GPU (if you have NVIDIA GPU):**
```bash
# Edit docker-compose.local.yml and uncomment the GPU sections
# Then run:
docker-compose -f docker-compose.local.yml up -d
```

**CPU-only (no GPU required):**
```bash
# GPU sections are commented by default
docker-compose -f docker-compose.local.yml up -d
```

5. **Access the interface**
Open your browser to: `http://localhost:7860`

The first startup will take several minutes as it downloads the model (~5-10GB) from HuggingFace.

6. **Monitor progress**
```bash
# View logs
docker-compose -f docker-compose.local.yml logs -f

# Check status
docker-compose -f docker-compose.local.yml ps
```

7. **Stop the container**
```bash
docker-compose -f docker-compose.local.yml down
```

#### Quick Run with Pre-built Image
If you want to use the pre-built image without building:
```bash
# Edit docker-compose.local.yml: comment out 'build' section, uncomment 'image' line
# Then run the same commands as above
```

#### Alternative: Docker Run Command
```bash
# CPU-only
docker run -d \
  --name canary-qwen \
  -p 7860:7860 \
  -v $(pwd)/cache:/root/.cache:rw \
  -v $(pwd)/data:/data:rw \
  -v $(pwd)/logs:/app/logs:rw \
  --shm-size=2g \
  gemneye/canary-qwen-2.5b-runpod:latest

# With GPU
docker run -d \
  --name canary-qwen \
  --gpus all \
  -p 7860:7860 \
  -v $(pwd)/cache:/root/.cache:rw \
  -v $(pwd)/data:/data:rw \
  -v $(pwd)/logs:/app/logs:rw \
  --shm-size=2g \
  gemneye/canary-qwen-2.5b-runpod:latest
```

### Option 2: RunPod Deployment

To deploy on RunPod, use the following command:

```bash
docker run -d \
  --name canary-qwen \
  --gpus all \
  -p 7860:7860 \
  -v /workspace/cache:/root/.cache:rw \
  -e GRADIO_SHARE=true \
  gemneye/canary-qwen-2.5b-runpod:latest
```

## 📁 Directory Structure

### Local Docker Setup
```
canary-qwen-2.5b-RunPod/
├── cache/                  # HuggingFace model cache (auto-created)
├── data/                   # Temporary audio files (auto-created)
├── logs/                   # Application logs (auto-created)
├── app.py                  # Main application
├── Dockerfile              # Docker image definition
├── docker-compose.local.yml  # Local Docker configuration
├── .env                    # Environment configuration (copy from .env.example)
└── .env.example            # Example environment variables
```

### RunPod Setup

```
/workspace/
├── models/                 # Model files (2.5B parameters)
│   └── canary-qwen-2.5b/
├── cache/                  # HuggingFace cache
├── data/                   # Temporary audio files
├── logs/                   # Application logs
├── venv/                   # Python virtual environment
├── activate.sh             # Environment activation script
├── launch.sh               # Application launch script
└── env_vars.sh             # Environment variables
```

## 🎵 Using the Interface

### Audio Requirements
- **Format**: WAV, FLAC, MP3, or other common audio formats
- **Sample Rate**: Automatically resampled to 16kHz
- **Channels**: Automatically converted to mono
- **Duration**: Optimal performance with <40 seconds
- **Language**: English only

### Interface Features

#### 1. Audio Upload
- Drag and drop audio files
- Record directly using microphone
- Automatic transcription on upload

#### 2. Transcription (ASR Mode)
- High-accuracy speech-to-text
- Automatic punctuation and capitalization
- Real-time processing

#### 3. LLM Analysis
- Ask questions about the transcribed content
- Summarization and analysis
- Content extraction and insights

### Example Prompts
```
"Summarize the main points discussed in the audio."
"What is the speaker's tone and emotion?"
"Extract any important dates, names, or numbers mentioned."
"What questions does the speaker ask?"
"Identify the key topics covered in this audio."
```

## 🛠️ Development and Customization

### Building the Container Locally
```bash
# Clone and build
git clone https://github.com/sruckh/canary-qwen-2.5b-RunPod.git
cd canary-qwen-2.5b-RunPod

# Build with Docker
docker build -t canary-qwen-2.5b .

# Or build with Docker Compose
docker-compose -f docker-compose.local.yml build
```

### Local Development
The `docker-compose.local.yml` file is pre-configured for local development:

```bash
# Start in development mode (with auto-rebuild)
docker-compose -f docker-compose.local.yml up --build

# Run in foreground to see logs
docker-compose -f docker-compose.local.yml up

# Run in background
docker-compose -f docker-compose.local.yml up -d
```

### Customizing the Interface
Edit `app.py` to modify:
- UI layout and styling
- Processing parameters (temperature, top_p, max_tokens)
- Model configuration
- Response formatting

After making changes, rebuild the container:
```bash
docker-compose -f docker-compose.local.yml up --build
```

## 📊 Performance Specifications

### Model Performance
- **Parameters**: 2.5 billion
- **RTFx**: 418 (Real-time factor)
- **WER**: 5.63% average on benchmarks
- **Languages**: English only

### Hardware Requirements
- **GPU**: NVIDIA GPU with CUDA support
- **Memory**: 8GB+ GPU memory recommended
- **Storage**: 10GB+ for model and cache
- **Network**: For model download and Gradio share

### Benchmarks
| Dataset | WER |
|---------|-----|
| AMI | 10.18% |
| GigaSpeech | 9.41% |
| LibriSpeech Clean | 1.60% |
| LibriSpeech Other | 3.10% |
| Earnings22 | 10.42% |

## 🔧 Configuration

### Environment Variables
| Variable | Default | Description |
|----------|---------|-------------|
| `GRADIO_SHARE` | `false` | Enable Gradio share links |
| `GRADIO_SERVER_NAME` | `0.0.0.0` | Server bind address |
| `GRADIO_SERVER_PORT` | `7860` | Server port |
| `MODEL_PATH` | `/models/canary-qwen-2.5b` | Model directory |
| `HF_HOME` | `/root/.cache` | HuggingFace cache |
| `CUDA_VISIBLE_DEVICES` | `0` | GPU selection |

### Model Configuration
The model supports two modes:
1. **ASR Mode**: Direct speech-to-text transcription
2. **LLM Mode**: Text analysis using the underlying language model

## 🐛 Troubleshooting

### Common Issues

#### Container Won't Start
```bash
# Check container status
docker-compose -f docker-compose.local.yml ps

# View logs
docker-compose -f docker-compose.local.yml logs

# Check disk space (need 20GB+ for model)
df -h
```

#### Model Download Issues
The first run downloads ~5-10GB from HuggingFace. This can take time:
```bash
# Monitor download progress
docker-compose -f docker-compose.local.yml logs -f

# If download fails, clear cache and retry
rm -rf cache/*
docker-compose -f docker-compose.local.yml restart
```

#### GPU Not Detected
```bash
# Check GPU availability (on host)
nvidia-smi

# Check nvidia-docker installation
docker run --rm --gpus all nvidia/cuda:12.6.3-base-ubuntu22.04 nvidia-smi

# Ensure GPU sections in docker-compose.local.yml are uncommented
```

#### Model Not Loading
```bash
# Check GPU availability
nvidia-smi

# Check container logs
docker logs canary-qwen-2.5b-local

# Check cache directory
ls -la cache/huggingface/
```

#### Audio Processing Errors
- Ensure audio file is valid format (WAV, MP3, FLAC, etc.)
- Check file size (<100MB recommended)
- Verify audio duration (<40 seconds optimal)
- Try converting to 16kHz mono WAV first

#### Memory Issues
- Reduce batch size in model configuration
- Ensure sufficient GPU memory (8GB+)
- For CPU-only: Ensure 16GB+ system RAM
- Monitor memory usage with `nvidia-smi` (GPU) or `htop` (CPU)

#### Port Already in Use
```bash
# Change port in .env file
echo "HOST_PORT=7861" >> .env

# Or stop conflicting service
sudo lsof -i :7860
```

### Performance Optimization
- **Use GPU**: GPU is 10-50x faster than CPU for inference
- **Audio Format**: Use 16kHz mono WAV for best performance
- **Segment Length**: Keep audio segments under 40 seconds
- **Storage**: Use SSD storage for model cache
- **Shared Memory**: Increase `shm_size` in docker-compose.local.yml if needed

## 📄 License

This project uses the NVIDIA Canary-Qwen-2.5B model under the CC-BY-4.0 license.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues and questions:
- Check the troubleshooting section
- Review application logs
- Verify RunPod environment configuration
- Ensure proper model installation

---

**Note**: This container works both on RunPod and locally with Docker. GPU acceleration is recommended for best performance but CPU-only operation is supported. See the Quick Start section for detailed local setup instructions.