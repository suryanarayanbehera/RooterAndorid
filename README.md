# Rooter Mobile App CI/CD Pipeline

## How to Use Before APK Release

### For Developers:

1. **Upload your APK** to a accessible URL (Google Drive, Dropbox, etc.)
2. **Go to GitHub Actions** in this repository
3. **Click "Pre-Release Mobile Tests"** workflow
4. **Click "Run workflow"** button
5. **Enter**:
   - APK URL (downloadable link)
   - Release version (e.g., 8.4.11)
6. **Click "Run workflow"**

### What Happens:

✅ **Tests run on GitHub cloud servers** (no need for developer's laptop)  
✅ **Automatic pass rate calculation**  
✅ **Release blocked if pass rate < 95%**  
✅ **Release approved if pass rate ≥ 95%**  
✅ **Test reports uploaded for review**  

### Release Decision:

- **Pass Rate ≥ 95%**: ✅ APK approved for Play Store release
- **Pass Rate < 95%**: ❌ Release blocked, fix issues first

### Example Usage:

```
APK URL: https://drive.google.com/file/d/xyz/download
Release Version: 8.4.11
```

The pipeline will test your APK and either approve or block the release based on test results.