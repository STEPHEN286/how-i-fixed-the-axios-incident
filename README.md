# How I Fixed the Axios Incident
I’m documenting the steps I used to investigate and resolve the Axios incident so other developers can fix it faster if they run into the same issue.


### Quick check

Run:

```bash
npm ls axios plain-crypto-js
```

Also inspect lockfiles for:

* `axios@1.14.1`
* `axios@0.30.4`
* `plain-crypto-js`

### If the result looks suspicious

1. Close VS Code and all terminals using the project
2. Restart the machine if Windows says a package folder is being used by another process
3. Delete `node_modules`
4. Delete old lockfiles if needed
5. Review `package.json`
6. Pin Axios to an exact safe version
7. Reinstall dependencies
8. Verify that `plain-crypto-js` is no longer present

### package.json cleanup

In my case, I removed dependency entries that did not belong in the project, including unusual entries such as:

```json
"peer": "...",
"dependencies": "..."
```

I also changed:

```json
"axios": "^1.14.0"
```

to:

```json
"axios": "1.14.0"
```

### Final verification

After reinstalling, confirm:

* Axios is installed
* `plain-crypto-js` is not installed

### Reusable checklist

```text
1. Run: npm ls axios plain-crypto-js
2. Search lockfiles for:
   - axios@1.14.1
   - axios@0.30.4
   - plain-crypto-js
3. If suspicious:
   - close VS Code and terminals
   - reboot if folder is locked
   - delete node_modules
   - delete old lockfile
   - pin axios to exact safe version
   - reinstall
4. Confirm:
   - axios is present
   - plain-crypto-js is not present
5. If bad versions were installed, rotate secrets
```
