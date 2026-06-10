# CephFS Workspace Platform

A modern web-based platform for managing CephFS workspaces with role-based access control, file browsing, and upload capabilities.



https://github.com/user-attachments/assets/28fb42bc-bd4f-45bc-aa34-164fec5b3271



## Features

- 🔐 **Role-Based Access Control** - Admin, Manager, and User roles
- 📁 **File Browser** - Browse and manage files in CephFS workspaces
- ⬆️ **File Upload** - Upload files with progress tracking
- 📊 **Storage Analytics** - Monitor storage usage and quotas
- 👥 **User Management** - Manage users, groups, and permissions
- 🔍 **Search** - Search across files and workspaces
- 📈 **Activity Tracking** - Audit logs and activity monitoring

## Quick Start

### Prerequisites

- Docker and Docker Compose
- CephFS mounted at `/mnt/cephfs`
- Ceph configuration files at `/etc/ceph/`

### Installation

1. **Extract the deployment package:**
   ```bash
   tar -xzf cephfs-workspace-deployment.tar.gz
   cd cephfs-workspace-platform
   ```

2. **Run the deployment script:**
   ```bash
   ./deploy.sh
   ```

3. **Access the platform:**
   - Open http://localhost in your browser
   - Login with: `admin` / `admin123`

### Manual Deployment

If you prefer manual deployment:

```bash
# 1. Setup environment
cp .env.example .env
nano .env  # Edit configuration

# 2. Start services
docker-compose up -d

# 3. Check status
docker-compose ps
```

## Configuration

Edit `.env` file to customize:

```bash
# Database
DB_NAME=cephfs_workspace
DB_USER=cephfs_user
DB_PASSWORD=your-secure-password

# Security
JWT_SECRET=your-secret-key

# CephFS
CEPHFS_MOUNT_PATH=/mnt/cephfs
CEPHFS_FS_NAME=cephfs

# Frontend
FRONTEND_PORT=80
```

## CephFS Structure

The platform expects CephFS subvolumes organized as:

```
/mnt/cephfs/volumes/{group}/{subvolume}/
```

Example:
```
/mnt/cephfs/volumes/engineering/project-a/
/mnt/cephfs/volumes/data-science/ml-models/
```

## Management Commands

```bash
# View logs
docker-compose logs -f

# Restart services
docker-compose restart

# Stop services
docker-compose down

# Update to latest version
docker-compose pull
docker-compose up -d
```

## Docker Images

All images are publicly available on Docker Hub:

- `ankushbehl/cephfs-workspace-backend:latest` - Backend API
- `ankushbehl/cephfs-workspace-frontend:latest` - Angular frontend
- `ankushbehl/cephfs-workspace-db:latest` - PostgreSQL with schema

## Architecture

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │ HTTP
       ▼
┌─────────────┐
│  Frontend   │ (Nginx + Angular)
│   Port 80   │
└──────┬──────┘
       │ API
       ▼
┌─────────────┐
│   Backend   │ (NestJS)
│  Port 3000  │
└──┬────┬─────┘
   │    │
   │    └──────┐
   ▼           ▼
┌──────┐  ┌────────┐
│ Redis│  │Postgres│
└──────┘  └────────┘
   │
   ▼
┌──────────┐
│  CephFS  │
└──────────┘
```

## Security Recommendations

1. **Change default passwords** immediately
2. **Use strong JWT_SECRET** in production
3. **Enable HTTPS** with reverse proxy (nginx/traefik)
4. **Restrict database** to internal network
5. **Regular backups** of PostgreSQL data
6. **Update images** regularly for security patches

## Troubleshooting

### Services won't start
```bash
# Check logs
docker-compose logs

# Verify CephFS mount
ls -la /mnt/cephfs/volumes/

# Check Ceph configuration
ls -la /etc/ceph/
```

### Permission errors
```bash
# Fix CephFS permissions
sudo chmod -R 755 /mnt/cephfs/volumes/
```

### Reset everything
```bash
# WARNING: This deletes all data
docker-compose down -v
docker-compose up -d
```

## Documentation

- [`DEPLOYMENT.md`](DEPLOYMENT.md) - Detailed deployment guide
- [`.env.example`](.env.example) - Configuration template
- [`docker-compose.yml`](docker-compose.yml) - Service definitions

## Support

For issues or questions:
- Check logs: `docker-compose logs -f`
- Review documentation in `DEPLOYMENT.md`
- Contact your platform administrator

## License

Proprietary - Internal Use Only

---

**Version**: 1.0.0  
**Last Updated**: June 2026
