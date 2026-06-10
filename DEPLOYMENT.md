# CephFS Workspace Platform - Deployment Guide

## Quick Start

### Prerequisites
- Docker and Docker Compose installed
- CephFS mounted on the host at `/mnt/cephfs`
- Ceph configuration files at `/etc/ceph/`

### 1. Setup Environment

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your settings
nano .env
```

### 2. Deploy

```bash
# Pull and start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

### 3. Access

- **Web UI**: http://localhost (or your configured port)
- **Default Login**: 
  - Username: `admin`
  - Password: `admin123`

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_NAME` | `cephfs_workspace` | Database name |
| `DB_USER` | `cephfs_user` | Database user |
| `DB_PASSWORD` | `cephfs_password` | Database password |
| `JWT_SECRET` | `change-me-in-production` | JWT signing secret |
| `CEPHFS_MOUNT_PATH` | `/mnt/cephfs` | CephFS mount point |
| `CEPHFS_FS_NAME` | `cephfs` | CephFS filesystem name |
| `CEPH_CONF` | `/etc/ceph/ceph.conf` | Ceph config file path |
| `CEPH_KEYRING` | `/etc/ceph/ceph.client.admin.keyring` | Ceph keyring path |
| `FRONTEND_PORT` | `80` | Frontend port |

### CephFS Structure

The platform expects CephFS subvolumes in this structure:
```
/mnt/cephfs/volumes/{group}/{subvolume}/
```

Example:
```
/mnt/cephfs/volumes/engineering/project-a/
/mnt/cephfs/volumes/data-science/ml-models/
```

## Management

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
```

### Restart Services
```bash
docker-compose restart
```

### Update to Latest Version
```bash
docker-compose pull
docker-compose up -d
```

## Troubleshooting

### Check Service Health
```bash
docker-compose ps
```

### Backend Not Starting
```bash
# Check backend logs
docker-compose logs backend

# Verify CephFS mount
ls -la /mnt/cephfs/volumes/

# Check Ceph config
ls -la /etc/ceph/
```

### Database Issues
```bash
# Reset database (WARNING: deletes all data)
docker-compose down -v
docker-compose up -d
```

### Permission Issues
```bash
# Ensure CephFS mount is accessible
sudo chmod -R 755 /mnt/cephfs/volumes/
```

## Docker Images

All images are available on Docker Hub:
- `ankushbehl/cephfs-workspace-backend:latest`
- `ankushbehl/cephfs-workspace-frontend:latest`
- `ankushbehl/cephfs-workspace-db:latest`

## Security Notes

1. **Change default passwords** in production
2. **Set strong JWT_SECRET** in `.env`
3. **Use HTTPS** in production (configure reverse proxy)
4. **Restrict database access** to internal network only
5. **Regular backups** of PostgreSQL data

## Support

For issues or questions, contact your platform administrator.