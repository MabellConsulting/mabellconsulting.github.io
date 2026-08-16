# mabellconsulting.github.io

Publishes the Tesla Fleet API public key for the Mabell Consulting home system.

- `/.well-known/appspecific/com.tesla.3p.public-key.pem` is the EC P-256 public key.
- Its private key stays on the Home Assistant host at `/config/tesla_fleet.key` and is never published.
- `.nojekyll` is required. Jekyll does not serve folders that start with a dot.

This repository holds no secret.