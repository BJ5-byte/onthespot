# Updating librespot-python Dependency

## When to update
- Check upstream (justin025/librespot-python) periodically for new commits
- Update when there are bug fixes, security patches, or features you need

## Update steps

1. **Check what changed upstream**
 - Compare your fork to upstream: https://github.com/justin025/librespot-python/compare/main...BJ5-byte:librespot-python:main
 - Review every commit since your pinned hash (4e70bc40b7a64f522a90c9e9026326ffa9d1580c)

2. **Audit new commits**
 - Look for new network calls or hardcoded URLs
 - Check for eval/exec/globals usage
 - Check for new dependencies added
 - Look for obfuscated or encoded strings
 - Flag anything that touches auth, credentials, or token handling

3. **Sync your fork**
 ```bash
 cd librespot-python
 git remote add upstream https://github.com/justin025/librespot-python.git
 git fetch upstream
 git merge upstream/main
 git push origin main
 ```

4. **Get the new commit hash**
 ```bash
 git rev-parse HEAD
 ```

5. **Update the pin in OnTheSpot**
 - Edit requirements.txt in your OnTheSpot fork
 - Replace the old commit hash with the new one
 - Commit with message: `chore: update librespot pin to <new-hash>`

6. **Test**
 - Install fresh: `pip install -r requirements.txt`
 - Verify the app launches and can authenticate

## Red flags to reject an update
- New outbound URLs to unknown domains
- Added eval/exec/subprocess calls
- New dependencies not on PyPI
- Obfuscated code or encoded payloads
- Changes to auth token handling without clear justification
