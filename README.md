# OpenForti-MS-SAML

Forti VPN that requires Microsoft SAML authentication to stay connected in the CLI environment.

# OpenFortiVPN + Puppeteer TOTP SAML Login Script

This repository contains two scripts to automate VPN login for SSL-VPN using SAML authentication with TOTP (Time-based One-Time Password):

- `login_and_get_cookie.js`: A Node.js script using Puppeteer to log in via SAML and extract the `SVPNCOOKIE`.
- `script.sh`: A shell script that runs the above script in a loop and connects to the VPN using `openfortivpn`.

## 🔧 Requirements

- Node.js (v18+ recommended)
- `openfortivpn`
- A valid TOTP secret key
- Your SAML login credentials (username and password)

## 📦 Installation

1.  Install Node.js and `openfortivpn`:

    ```bash
    sudo apt install nodejs npm openfortivpn
    ```

1.  Install Node.js packages
    From the directory where login_and_get_cookie.js is located:

    ```bash
    npm ci
    ```

Dependencies are declared in `package.json` and locked in `package-lock.json`. Renovate opens dependency update PRs. `timers/promises` is built into Node.js and does not require an npm package.

The script uses the otplib v12 `authenticator` API; upgrading to v13 requires an API migration. Puppeteer v25 requires Node.js 22.12 or newer, so the initial dependency version remains on v24 to preserve the documented Node.js 18 requirement. Major upgrades are reviewed separately.

## 🛠️ Configuration

### Set environment variables

You can either modify them directly in `script.sh`:

```sh
export SVPN_USER="your_username"
export SVPN_PASS="your_password"
export TOTP_SECRET="your_totp_secret"
export VPN_GW="your_vpn_gateway"
export VPN_PORT="your_vpn_gateway_port"
```

## ▶️ Usage

Make the shell script executable

```bash
chmod +x script.sh
```

Then run:

```bash
./script.sh
```

## 📄 Logging

All output is logged to: `~/vpn.log`

## ⚙️ sudo Without Password (Optional)

To avoid entering your password every time for openfortivpn, you can allow passwordless sudo for the exact command that `script.sh` runs:

```bash
sudo visudo
```

Add the following line. Replace `your_username`, `your_vpn_gateway` and `your_vpn_gateway_port` with the user that runs `script.sh` and the `VPN_GW` and `VPN_PORT` values set in it:

```
your_username ALL=(root) NOPASSWD: /usr/bin/openfortivpn your_vpn_gateway\:your_vpn_gateway_port/remote/saml/start --cookie-on-stdin
```

- Keep the backslash before the colon. sudoers requires `:` in command arguments to be escaped.
- The arguments must match the command in `script.sh` exactly. Update this line whenever you change the gateway, the port, or the options.
- Do not use wildcards, and do not leave the arguments out. A rule with only `/usr/bin/openfortivpn` allows every option, including `--pppd-plugin`, which loads a shared library as root. That is the same as giving the user root access without a password.
- If you added `your_username ALL=(ALL) NOPASSWD: /usr/bin/openfortivpn` from an earlier version of this README, delete that line. It stays in effect until you do.

Run `sudo -l` as that user to check which commands are allowed.

## 🧪 Debugging

### ❗️ Running as root causes Chrome launch error

If you run the script as the root user (e.g. via sudo node login_and_get_cookie.js), Puppeteer may fail to launch Chrome and show an error like the following:

```
Error: Could not find Chrome (ver. 137.0.7151.70). This can occur if either
1. you did not perform an installation before running the script (e.g. `npx puppeteer browsers install chrome`) or
2. your cache path is incorrectly configured (which is: /root/.cache/puppeteer).
```

This happens because:

- Chrome was installed for your normal user, but root has a different home directory and cache path (/root/.cache/puppeteer).
- Chrome also refuses to start as root while its sandbox is enabled, and this script keeps the sandbox enabled.

Run the script as your normal user. `script.sh` uses sudo only for `openfortivpn`.

### ❗️ "No usable sandbox!"

The script handles your VPN credentials, so it runs Chrome with the sandbox enabled. Ubuntu 23.10 and newer block the user namespaces that the sandbox needs for the Chrome that Puppeteer downloads, and the launch fails with `No usable sandbox!`. Do not work around this with `--no-sandbox`. Use one of the following instead:

- If Google Chrome is installed, use its sandbox helper. Add this line to `script.sh`:

  ```bash
  export CHROME_DEVEL_SANDBOX=/opt/google/chrome/chrome-sandbox
  ```

- Otherwise, allow user namespaces for the downloaded Chrome with an AppArmor profile. Create `/etc/apparmor.d/openforti-chrome` with the following content (replace your_username):

  ```
  abi <abi/4.0>,
  include <tunables/global>

  profile openforti-chrome /home/your_username/.cache/puppeteer/chrome/*/chrome-linux64/chrome flags=(unconfined) {
    userns,
  }
  ```

  Then load it:

  ```bash
  sudo apparmor_parser -r /etc/apparmor.d/openforti-chrome
  ```

See the [Chromium documentation](https://chromium.googlesource.com/chromium/src/+/main/docs/security/apparmor-userns-restrictions.md) for details.

### ❗️ The cookie is not obtained

If the cookie is not obtained, check the following:

- Your credentials and TOTP secret are correct.
- The page layout has not changed (e.g. different selectors).
- Network issues or certificate errors.

You can also modify the script to run in non-headless mode:

```javascript
const browser = await puppeteer.launch({
  headless: false,
  env: browserEnv
});
```
