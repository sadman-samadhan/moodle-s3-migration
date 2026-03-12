# Migrating Moodledata to AWS S3 — Developer Guide

> **Plugin**: [`alternative_file_system`](https://moodle.org/plugins/local_alternative_file_system)
> **Prerequisite**: Moodle 4.x+, PHP 8.x, AWS Account

---

## How It Works

Moodle's `file_storage.php` checks `$CFG->alternative_file_system_class` at boot. If set, Moodle uses that class instead of the default `file_system_filedir` (which reads/writes to `$CFG->dataroot/filedir`). The `local_alternative_file_system` plugin provides an S3-backed implementation.

```mermaid
graph LR
    A[Moodle Core] -->|file_storage.php| B{alternative_file_system_class set?}
    B -->|No| C["file_system_filedir<br>moodledata/filedir (local disk)"]
    B -->|Yes| D[external_file_system<br>AWS S3 Bucket]
```

---

## Phase 1: AWS Setup

### 1.1 Create an S3 Bucket

```bash
# Replace YOUR_BUCKET_NAME and YOUR_REGION with your values
aws s3 mb s3://YOUR_BUCKET_NAME --region YOUR_REGION
```

> [!TIP]
> Choose the AWS region closest to your Moodle server to minimize latency.

**Bucket settings:**
- **Block Public Access**: Keep ALL options enabled (default)
- **Versioning**: Optional but recommended for rollback safety
- **Default Encryption**: Enable SSE-S3 (server-side encryption)

### 1.2 Create an IAM User with Least-Privilege Permissions

Create a dedicated IAM user (e.g., `moodle-s3-user`) with **programmatic access only**:

```bash
aws iam create-user --user-name moodle-s3-user
aws iam create-access-key --user-name moodle-s3-user
```

Save the **Access Key ID** and **Secret Access Key** from the output.

### 1.3 Attach an IAM Policy

Create a policy file `moodle-s3-policy.json`:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "MoodleS3Access",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::YOUR_BUCKET_NAME",
                "arn:aws:s3:::YOUR_BUCKET_NAME/*"
            ]
        }
    ]
}
```

Apply the policy:

```bash
aws iam put-user-policy \
    --user-name moodle-s3-user \
    --policy-name MoodleS3Policy \
    --policy-document file://moodle-s3-policy.json
```

### 1.4 Verify Access

```bash
export AWS_ACCESS_KEY_ID="YOUR_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="YOUR_SECRET_KEY"

# Test upload, download, and delete
echo "test" > /tmp/s3test.txt
aws s3 cp /tmp/s3test.txt s3://YOUR_BUCKET_NAME/test.txt
aws s3 cp s3://YOUR_BUCKET_NAME/test.txt /tmp/s3test_download.txt
cat /tmp/s3test_download.txt  # Should print "test"
aws s3 rm s3://YOUR_BUCKET_NAME/test.txt
```

---

## Phase 2: Install the Plugin

### 2.1 Download and Install

```bash
# Navigate to the Moodle local plugins directory
cd /path/to/moodle/local

# Option A: via Git
git clone https://github.com/moodlehq/moodle-local_alternative_file_system.git alternative_file_system

# Option B: via download from Moodle plugins directory
# Download the zip from https://moodle.org/plugins/local_alternative_file_system
# unzip local_alternative_file_system_moodle4x_*.zip -d /path/to/moodle/local/

# Fix ownership (adjust user/group to match your web server)
sudo chown -R www-data:www-data /path/to/moodle/local/alternative_file_system
```

> [!WARNING]
> Ensure the plugin version matches your Moodle version. Check the plugin's `version.php` after downloading.

### 2.2 Run Moodle Upgrade

```bash
# CLI upgrade (recommended for production)
sudo -u www-data php /path/to/moodle/admin/cli/upgrade.php
```

Or visit `https://your-moodle-url/admin/index.php` in your browser to trigger the upgrade notification.

---

## Phase 3: Configure the Plugin

### 3.1 Configure S3 Settings via Moodle Admin

Navigate to: **Site Administration → Plugins → Local plugins → Alternative file system**

Set the following:

| Setting | Value |
|---------|-------|
| **Storage type** | `Amazon S3` |
| **Bucket name** | Your S3 bucket name |
| **Region** | Your AWS region (e.g. `us-east-1`) |
| **Access Key** | Your IAM user's access key |
| **Secret Key** | Your IAM user's secret key |

> [!NOTE]
> The plugin may also support configuring presigned URL expiration time and CDN endpoint. Set presigned URL expiration to a reasonable value (e.g., 60 minutes).

### 3.2 Update `config.php`

Edit your Moodle `config.php` and add the alternative file system class **before** the `require_once` for `setup.php`:

```php
// --- S3 Alternative File System ---
$CFG->alternative_file_system_class = '\local_alternative_file_system\external_file_system';

require_once(__DIR__ . '/lib/setup.php');
```

> [!CAUTION]
> **Do NOT remove `$CFG->dataroot`!** Even with S3, Moodle still uses the local dataroot for cache, sessions, temp files, trashdir, and other non-filedir data. Only the `filedir/` contents move to S3.

---

## Phase 4: Migrate Existing Files

### 4.1 Pre-Migration Checklist

- [ ] **Full database backup**
  ```bash
  mysqldump -u DB_USER -p DB_NAME > /tmp/moodle_pre_s3_migration_$(date +%Y%m%d).sql
  ```
- [ ] **Full moodledata backup**
  ```bash
  tar -czf /tmp/moodledata-backup-$(date +%Y%m%d).tar.gz /path/to/moodledata/
  ```
- [ ] **Enable maintenance mode**
  ```bash
  sudo -u www-data php /path/to/moodle/admin/cli/maintenance.php --enable
  ```
- [ ] **Verify S3 bucket is accessible** (use the test from Phase 1.4)

### 4.2 Run the Migration

The plugin provides a built-in migration mechanism:

**Option A: Admin UI**

Navigate to: **Site Administration → Plugins → Local plugins → Alternative file system → Migration**

Click the migration button to begin transferring files from the local `filedir/` to S3.

**Option B: CLI (Recommended for large datasets)**

```bash
# Check if the plugin provides a CLI script
ls /path/to/moodle/local/alternative_file_system/cli/

# Typically run with:
sudo -u www-data php /path/to/moodle/local/alternative_file_system/cli/migrate.php
```

> [!IMPORTANT]
> For large filedir directories, migration could take **hours** depending on size and network speed. Run in a `screen` or `tmux` session:
> ```bash
> screen -S moodle-s3-migration
> sudo -u www-data php /path/to/moodle/local/alternative_file_system/cli/migrate.php
> # Detach: Ctrl+A, D | Reattach: screen -r moodle-s3-migration
> ```

### 4.3 Monitor Migration Progress

```bash
# Check how many files are in S3
aws s3 ls s3://YOUR_BUCKET_NAME --recursive --summarize | tail -3

# Compare with local filedir count
find /path/to/moodledata/filedir -type f | wc -l
```

---

## Phase 5: Validation

### 5.1 Functional Testing

Once migration completes:

```bash
# Disable maintenance mode
sudo -u www-data php /path/to/moodle/admin/cli/maintenance.php --disable
```

Test the following manually:

| Test Case | How to Verify |
|-----------|---------------|
| **Course file downloads** | Enrol in a course and download uploaded resources |
| **User profile pictures** | Check user profile pages for avatar display |
| **Assignment submissions** | Submit a file as a student, then download it as teacher |
| **SCORM packages** | Launch a SCORM package and verify playback |
| **Backup/Restore** | Run a course backup and verify it completes |
| **New file uploads** | Upload a file to a course → verify it appears in S3 |

### 5.2 Verify S3 is Being Used

```bash
# Upload a new file via Moodle, then check S3 for recent objects
aws s3 ls s3://YOUR_BUCKET_NAME --recursive | sort -k1,2 | tail -5
```

### 5.3 Check Moodle Logs

```bash
# Watch your web server error log for file system issues
tail -f /var/log/apache2/error.log   # Apache
tail -f /var/log/nginx/error.log     # Nginx
```

In Moodle: **Site Administration → Reports → Logs** — check for any file-related errors.

---

## Phase 6: Post-Migration Cleanup

### 6.1 Remove Local Filedir (Only After Full Validation)

> [!CAUTION]
> Only do this after **thorough testing** and at least **1-2 weeks** of running on S3 in production without issues.

```bash
# Check how much space will be freed
du -sh /path/to/moodledata/filedir/

# Archive as a last-resort backup
tar -czf /tmp/filedir-archive-final.tar.gz /path/to/moodledata/filedir/

# Then remove
rm -rf /path/to/moodledata/filedir/*
```

### 6.2 Ensure Cron is Running

The plugin relies on Moodle cron for background tasks:

```bash
# Verify cron is configured
crontab -u www-data -l

# Should contain something like:
# */1 * * * * /usr/bin/php /path/to/moodle/admin/cli/cron.php > /dev/null 2>&1
```

---

## Rollback Plan

If something goes wrong, you can revert:

1. **Remove the `alternative_file_system_class` line** from `config.php`
2. **Restore the local filedir** from your backup:
   ```bash
   tar -xzf /tmp/moodledata-backup-YYYYMMDD.tar.gz -C /
   ```
3. **Restore the database** if needed:
   ```bash
   mysql -u DB_USER -p DB_NAME < /tmp/moodle_pre_s3_migration_YYYYMMDD.sql
   ```
4. Moodle will immediately fall back to reading from the local `filedir/`

---

## Architecture Overview

After migration, your system looks like this:

```mermaid
graph TB
    subgraph "Moodle Server"
        M[Moodle PHP App] --> FS[file_storage.php]
        FS --> EFS["external_file_system<br>(local_alternative_file_system)"]
        M --> DR["moodledata/<br>(cache, sessions, temp, lang)"]
    end

    subgraph "AWS Cloud"
        EFS -->|"Read/Write via AWS SDK"| S3["S3 Bucket"]
        S3 --> ENC["SSE-S3 Encryption"]
    end

    subgraph "End Users"
        U[Browser] -->|"Presigned URL"| S3
        U -->|HTTP| M
    end

    style S3 fill:#FF9900,color:#000
    style M fill:#1a73e8,color:#fff
    style U fill:#34a853,color:#fff
```

## What Stays Local vs. What Moves to S3

> [!NOTE]
> **`$CFG->dataroot` is still required.** Only `filedir/` moves to S3. Everything else stays local.

| Directory | Location | Purpose |
|-----------|----------|---------|
| `filedir/` | ~~Local~~ → **S3** | All uploaded content (courses, submissions, etc.) |
| `cache/` | Local | MUC file cache |
| `sessions/` | Local | PHP session files |
| `temp/` | Local | Temporary processing files |
| `trashdir/` | Local | Deleted file staging |
| `localcache/` | Local | Local caches |
| `lang/` | Local | Language packs |
| `models/` | Local | Analytics models |
