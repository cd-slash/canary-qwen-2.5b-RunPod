# Local Docker Setup - Quick Reference

This guide provides quick instructions for running Canary-Qwen-2.5B locally using Docker.

## Prerequisites

- Docker and Docker Compose installed
- (Optional) NVIDIA GPU with nvidia-docker for GPU acceleration
- 20GB+ free disk space
- 8GB+ RAM

## Quick Start

### 1. Clone and Setup

```bash
git clone https://github.com/sruckh/canary-qwen-2.5b-RunPod.git
cd canary-qwen-2.5b-RunPod
mkdir -p cache data logs
```

### 2. Run with Docker Compose (Recommended)

**CPU-only (default):**
```bash
docker-compose -f docker-compose.local.yml up -d
```

**With GPU:**
```bash
# First, edit docker-compose.local.yml and uncomment the GPU sections:
# Lines with: deploy, resources, reservations, devices, runtime: nvidia

docker-compose -f docker-compose.local.yml up -d
```

**Monitor startup:**
```bash
docker-compose -f docker-compose.local.yml logs -f
```

### 3. Access the Interface

Open your browser: **http://localhost:7860**

> First startup takes 5-10 minutes to download the model from HuggingFace.

### 4. Stop the Container

```bash
docker-compose -f docker-compose.local.yml down
```

## Alternative: Docker Run

**CPU-only:**
```bash
docker run -d \
  --name canary-qwen \
  -p 7860:7860 \
  -v $(pwd)/cache:/root/.cache:rw \
  -v $(pwd)/data:/data:rw \
  -v $(pwd)/logs:/app/logs:rw \
  --shm-size=2g \
  gemneye/canary-qwen-2.5b-runpod:latest
```

**With GPU:**
```bash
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

## Configuration

### Environment Variables (Optional)

```bash
# Copy example and customize
cp .env.example .env

# Edit .env to change:
# - HOST_PORT (default: 7860)
# - GRADIO_SHARE (default: false)
# - CUDA_VISIBLE_DEVICES (default: 0)
```

### Building Locally

If you want to build the image yourself instead of using the pre-built image:

```bash
# Edit docker-compose.local.yml:
# - Comment out the 'image:' line
# - Uncomment the 'build:' section

# Then build and run
docker-compose -f docker-compose.local.yml build
docker-compose -f docker-compose.local.yml up -d
```

## Useful Commands

```bash
# View logs
docker-compose -f docker-compose.local.yml logs -f

# Check status
docker-compose -f docker-compose.local.yml ps

# Restart container
docker-compose -f docker-compose.local.yml restart

# Stop container
docker-compose -f docker-compose.local.yml down

# Rebuild after code changes
docker-compose -f docker-compose.local.yml up --build -d

# Remove all data (clear cache, start fresh)
docker-compose -f docker-compose.local.yml down -v
rm -rf cache data logs
```

## Troubleshooting

### Container won't start
```bash
# Check logs
docker-compose -f docker-compose.local.yml logs

# Check disk space
df -h
```

### Model download fails
```bash
# Clear cache and retry
rm -rf cache/*
docker-compose -f docker-compose.local.yml restart
```

### GPU not working
```bash
# Test GPU on host
nvidia-smi

# Test nvidia-docker
docker run --rm --gpus all nvidia/cuda:12.6.3-base-ubuntu22.04 nvidia-smi

# Make sure GPU sections are uncommented in docker-compose.local.yml
```

### Port already in use
```bash
# Use different port
echo "HOST_PORT=7861" >> .env
docker-compose -f docker-compose.local.yml up -d
```

## Performance Notes

- **GPU vs CPU**: GPU is 10-50x faster than CPU
- **First Run**: Model download takes 5-10 minutes
- **Audio Format**: Best results with 16kHz mono WAV
- **Audio Length**: Optimal performance with <40 seconds
- **Memory**: 8GB GPU VRAM or 16GB system RAM recommended

## More Information

See [README.md](README.md) for detailed documentation, features, and advanced configuration.
