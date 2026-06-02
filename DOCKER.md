# Docker Setup Guide for LiForce Project

## Overview
This guide explains how to run the LiForce blood donation platform using Docker and Docker Compose.

## Prerequisites
- Docker: [Install Docker](https://docs.docker.com/get-docker/)
- Docker Compose: [Install Docker Compose](https://docs.docker.com/compose/install/)

## Files Created
- `Dockerfile` - Production multi-stage build
- `Dockerfile.dev` - Development build with hot-reload
- `docker-compose.yml` - Production orchestration
- `docker-compose.dev.yml` - Development orchestration
- `.dockerignore` - Files to exclude from Docker builds

## Quick Start

### Production Build & Run
```bash
# Build the image
docker-compose build

# Start the container
docker-compose up

# Run in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop containers
docker-compose down
```

The app will be available at: **http://localhost:5173**

### Development Mode (with Hot-Reload)
```bash
# Start development server with hot-reload
docker-compose -f docker-compose.dev.yml up

# Run in background
docker-compose -f docker-compose.dev.yml up -d

# View logs
docker-compose -f docker-compose.dev.yml logs -f
```

The app will be available at: **http://localhost:5173** with hot-module replacement enabled.

## Common Commands

### Build Commands
```bash
# Production build
docker-compose build

# Development build
docker-compose -f docker-compose.dev.yml build --no-cache

# Rebuild without cache
docker-compose build --no-cache
```

### Running Containers
```bash
# Start services
docker-compose up

# Start in detached mode (background)
docker-compose up -d

# Stop services
docker-compose down

# Remove volumes as well
docker-compose down -v

# Restart services
docker-compose restart
```

### Viewing Logs
```bash
# View all logs
docker-compose logs

# Follow logs in real-time
docker-compose logs -f

# View logs for specific service
docker-compose logs -f liforce-app
```

### Interactive Commands
```bash
# Access container shell
docker exec -it liforce-app sh

# Run npm commands inside container
docker exec -it liforce-app npm run build

# Run npm run lint inside container
docker exec -it liforce-app npm run lint
```

### Cleanup
```bash
# Remove stopped containers
docker-compose rm

# Remove all images
docker rmi liforce2-liforce-app:latest

# Complete cleanup (containers, images, volumes)
docker system prune -a --volumes
```

## Environment Configuration

### Production
- Port: 5173
- Node Environment: production
- Server: Serve (lightweight production server)

### Development
- Port: 5173
- Node Environment: development
- Server: Vite dev server with hot-reload
- Source files are mounted as volumes for live editing

## Docker Image Details

### Production Image
- **Base**: Node 20 Alpine (lightweight)
- **Size**: ~200MB (optimized)
- **Build Stages**: 2-stage build for smaller final image
- **Health Check**: Enabled (30s interval)
- **Restart Policy**: unless-stopped

### Development Image
- **Base**: Node 20 Alpine
- **Features**: Hot-reload support
- **Volumes**: Source code mounted for live editing
- **Port**: 5173 exposed for Vite dev server

## Networking

All services communicate through the `liforce-network` bridge network:
- Service name: `liforce-app` (use for Docker-to-Docker communication)
- External access: `http://localhost:5173`

## Troubleshooting

### Port Already in Use
```bash
# Find process using port 5173
lsof -i :5173

# Kill process
kill -9 <PID>

# Or use different port in docker-compose.yml
# Change "5173:5173" to "3000:5173"
```

### Hot-Reload Not Working
- Ensure using `docker-compose.dev.yml`
- Check volume mounts are correct
- Restart with: `docker-compose -f docker-compose.dev.yml restart`

### Build Failures
```bash
# Clear Docker build cache
docker builder prune

# Rebuild without cache
docker-compose build --no-cache
```

### Container Won't Start
```bash
# Check logs
docker-compose logs liforce-app

# Inspect container
docker inspect liforce-app

# Remove and rebuild
docker-compose down -v
docker-compose build --no-cache
docker-compose up
```

## Performance Tips

1. **Use .dockerignore** - Reduces build context size
2. **Multi-stage builds** - Production image is smaller and faster
3. **Alpine Linux** - Lightweight base image (~5MB)
4. **Volume mounts** - Use `.dockerignore` to skip unnecessary files
5. **Build cache** - Docker caches layers; change frequently modified code last in Dockerfile

## Security Considerations

1. **Non-root user** - Consider adding USER directive in Dockerfile
2. **Secrets** - Use Docker secrets or environment variables, never hardcode
3. **Registry** - For production, push to private registry
4. **Image scanning** - Scan images for vulnerabilities: `docker scan <image>`

## Production Deployment

### Using Docker Stack (Swarm)
```bash
docker stack deploy -c docker-compose.yml liforce
```

### Using Kubernetes
```bash
# Convert Compose to Kubernetes manifests
kompose convert

# Deploy to cluster
kubectl apply -f .
```

### Cloud Deployment
- **Docker Hub**: `docker push yourusername/liforce-app:latest`
- **AWS ECR, Google Cloud Registry, Azure Container Registry**: Follow platform-specific guides
- **Vercel/Netlify**: Use their Docker deployment options

## Optional: Nginx Reverse Proxy

Uncomment the nginx service in `docker-compose.yml` to use Nginx as a reverse proxy.

Create `nginx.conf`:
```nginx
upstream liforce-app {
    server liforce-app:5173;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://liforce-app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Vite Documentation](https://vitejs.dev/)
- [Node.js Best Practices in Docker](https://github.com/nodejs/docker-node/blob/main/docs/general/README.md)

## Support

For issues or questions:
1. Check logs: `docker-compose logs -f`
2. Verify Docker installation: `docker --version && docker-compose --version`
3. Check port availability: `lsof -i :5173`
4. Review Dockerfile syntax: `docker build --help`
