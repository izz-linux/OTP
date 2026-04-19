# go-otp

![Go Version](https://img.shields.io/badge/go-1.17+-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A lightweight Go CLI for generating TOTP codes (Google Authenticator-compatible) from secrets stored in a `.env` file.

## Features

- Generates RFC 6238-compliant TOTP codes
- Reads secrets from a `.env` file — no secrets in source code
- Hand-rolled HMAC-SHA1 implementation (no external auth dependencies)
- Supports QR code URL generation for onboarding new authenticator apps
- Easily extensible to add more services

## How it Works

go-otp implements the TOTP algorithm (RFC 6238) using HMAC-SHA1. Each code is derived from a base32-encoded secret and the current 30-second time window — the same mechanism used by Google Authenticator and compatible apps.

## Prerequisites

- Go 1.17+

## Installation

```bash
git clone https://github.com/izz-linux/otp.git
cd otp
go build .
```

## Configuration

Copy `.env.example` to `.env` and fill in your base32-encoded TOTP secrets:

```env
LASTPASS_SECRET=YOUR_BASE32_SECRET_HERE
DROPBOX_SECRET=YOUR_BASE32_SECRET_HERE
```

> Secrets are excluded from version control via `.gitignore`. Never commit your `.env` file.

## Usage

```bash
./otp
```

Example output:

```
The current OTP for lastpass is 482910
The current OTP for dropbox is 039471
```

To add a new service, add its secret to `.env` and call `showOTP` in `main.go`.

## Contributing

Contributions are welcome! To add support for a new service:

1. Add `YOUR_SERVICE_SECRET=...` to your `.env`
2. Call `showOTP("your-service", os.Getenv("YOUR_SERVICE_SECRET"))` in `main.go`
3. Open a PR with a brief description of the change

Bug reports and feature requests are welcome via [GitHub Issues](https://github.com/izz-linux/otp/issues).

## License

MIT — see [LICENSE](LICENSE) for details.
TOTP implementation inspired by [fireheart.in](https://blog.fireheart.in/).
