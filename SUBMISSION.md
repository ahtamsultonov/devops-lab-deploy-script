# Submission

Fork URL: https://github.com/ahtamsultonov/devops-lab-deploy-script 

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**

1. It checks that exactly one version argument was provided and that the requested version exists in the incoming/ directory.
2. It identifies the currently deployed version by reading the current symlink.
3. It checks whether the requested version is already live and healthy. If so, it exits without doing unnecessary work.
4. It copies the new version into a temporary directory inside releases/, then renames that directory to its final version name.
5. It creates a new symlink pointing to the requested release and atomically replaces the existing current symlink.
6. It restarts the application.
7. It checks the application's health endpoint. If the check fails, it switches the symlink back to the previous release and restarts the application.
8. Finally, it removes old releases while keeping the newest three.

### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**

15:40:13 deploy v1.2.0 (previous: v1.1.0)
15:40:13 switching current -> v1.2.0
15:40:25 v1.2.0 health check FAILED - rolling back
15:40:26 rolled back to v1.1.0

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**
== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
Terminated                 setsid nohup python3 app.py > "$H/app.log" 2>&1
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  /home/Akhtam/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3)
