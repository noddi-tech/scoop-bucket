# 🚗 Noddi & Dekkfix in your terminal, on Windows

Book a tire change, check your tire hotel or move a visit, without opening a
browser. This is the public Scoop bucket for the **`noddi`**, **`dekkfix`** and **`navio`**
commands. No GitHub account needed. ✨

## 📦 Install

```powershell
scoop bucket add navio https://github.com/noddi-tech/scoop-bucket
scoop install navio/noddi
scoop install navio/dekkfix   # if you are a Dekkfix customer
scoop install navio/navio     # Navio staff and partners
```

No Scoop yet? See [scoop.sh](https://scoop.sh). On macOS or Linux, use
[Homebrew](https://github.com/noddi-tech/homebrew-tap) instead. 🍺

## 🔐 Sign in

```powershell
noddi auth login            # opens your browser
noddi auth login --device   # no browser here? approve with a code on your phone
noddi auth status
```

Sign in with your phone number, a passkey, or email and password, just like
in the app. 🔒 The command never sees your password: never type it in the
terminal.

## 🛠️ What you can do

The examples use `noddi`; `dekkfix` works the same way.

```powershell
# 🚙 Your cars and addresses
noddi car add AB12345
noddi address list

# 🔎 What can be done for this car, and when?
noddi service options --address 123 --plate AB12345
noddi delivery-window list --address 123 --service 11

# 📅 Book, list or cancel
noddi booking create --address 123 --car AB12345:11 --window 456 `
  --starts-at 2026-12-01T08:00:00+01:00 --ends-at 2026-12-01T10:00:00+01:00
noddi booking list
noddi booking cancel 789

# 🛞 Tires in storage
noddi wheel-storage list
```

Every command answers in JSON, and `--help` on any command shows its
options. 💡

## 🔄 Keep it up to date

```powershell
scoop update noddi
```

## 🙋 Need help?

Contact Noddi customer service through the app or at
[noddi.no](https://noddi.no), or Dekkfix at [dekkfix.no](https://dekkfix.no).

---

<sub>🏗️ The binaries are attached to `navio-cli-<version>` releases in
[noddi-tech/homebrew-tap](https://github.com/noddi-tech/homebrew-tap/releases),
and the [`update-manifest`](.github/workflows/update-manifest.yml) workflow
sets each manifest's version, url and hash from it.</sub>
