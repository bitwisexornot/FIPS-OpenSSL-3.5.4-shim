# FIPS-OpenSSL-3.5.4-shim
One way of providing verified FIPS on a hosted newer LTS OpenSSL

### 1) Updated docs + C++ example

* `examples/example.cpp` now demonstrates:

  * **master init** (DEFAULT) + ordinary OpenSSL calls
  * explicit per-call contexts remain available
* `README.md`, `DOCUMENTATION.md`, `Makefile` help updated
* `CHECKPOINT.md` updated for r1.0.0

---

## 2) Updated steps (copy/paste)

```markdown
Step-1 (Build + stage)
- Place upstream zips:
  - upstream/openssl-3.1.2/openssl-openssl-3.1.2.zip
  - upstream/openssl-3.5.4/openssl-openssl-3.5.4.zip
- Build/stage:
  - make clean all

Step-2 (Per-machine config generation in *final* install directory)
- On each target machine (after final path is known):
  - cd app_bundle
  - bash ./gen_fipsmodule.sh
- Confirm the appdir now contains:
  - fipsmodule.cnf
  - openssl-fips.cnf
  - openssl-current.cnf
  - openssl-default.cnf
  - openssl.cnf              # CLI convenience; Prefer-FIPS (matches DEFAULT mode)
  - ossl-modules/{fips.*,base.*,default.*} (legacy.* optional)

(Optional) Step-2b (Bundle sanity checks)
- Run:
  - make verify
  OR
  - APP_DIR=/abs/path/to/app_bundle bash scripts/60_verify_app_bundle.sh

Step-3 (Integrate into your app)
- Add to your app build (library API):
  - include/wave/openssl_provider.h
  - src/openssl_provider.c

- OPTIONAL (example-only call-site routing helper ABOVE this layer):
  - copy from:
    - examples/route_policy.h
    - examples/route_policy.c

Step-3a (Preferred: "master init" so ordinary OpenSSL calls use the chosen mode)
- At process startup (before any other OpenSSL calls):
  - wave_openssl_provider_master_init(WAVE_OPENSSL_PATH_DEFAULT);  # Prefer-FIPS auto-routing

- Then use OpenSSL normally:
  - SSL_CTX *sslctx = SSL_CTX_new(TLS_method());
  - EVP_MD_fetch(NULL, "SHA256", NULL);  # NULL => default libctx (now configured)

Notes:
- master init is one-time; do not attempt to switch modes later.
- if you need simultaneous FIPS + non-FIPS in one process, use per-call contexts (Step-3b).

Step-3b (Explicit per-call contexts; Pattern B isolation)
- At startup:
  - wave_openssl_provider_t prov;
  - wave_openssl_provider_init(&prov);

- For approved-only crypto/TLS (validated provider path):
  - ctx = wave_openssl_provider_select_libctx(&prov, WAVE_OPENSSL_PATH_FIPS);
  - ssl_ctx = wave_openssl_provider_ssl_ctx_new(&prov, WAVE_OPENSSL_PATH_FIPS, TLS_method());

- For non-approved crypto/TLS (current provider path):
  - ctx = wave_openssl_provider_select_libctx(&prov, WAVE_OPENSSL_PATH_CURRENT);
  - ssl_ctx = wave_openssl_provider_ssl_ctx_new(&prov, WAVE_OPENSSL_PATH_CURRENT, TLS_method());

- For "DEFAULT" auto routing (Prefer-FIPS fallback to current+legacy):
  - ctx = wave_openssl_provider_select_libctx(&prov, WAVE_OPENSSL_PATH_DEFAULT);
  - ssl_ctx = wave_openssl_provider_ssl_ctx_new(&prov, WAVE_OPENSSL_PATH_DEFAULT, TLS_method());

- HARD RULE: do not mix objects across contexts
  (EVP_PKEY/SSL_CTX/SSL*/fetched EVP_MD/EVP_CIPHER/etc.)

Step-4 (Enable legacy algorithms in CURRENT/DEFAULT only)
- Rebuild host without no-legacy:
  - OPENSSL_354_CONFIG_OPTS='enable-fips no-shared' make clean all
- At runtime:
  - wave_openssl_provider_try_load_legacy(&prov);  # CURRENT/DEFAULT only

Step-5 (Prove behavior)
- Build/run:
  - samples/demo_provider.c
  - samples/demo_master_init.c
  - samples/demo_tls_dual_path.c
  - examples/demo_route_helper.c   # example-only routing policy
  - examples/example.cpp           # C++20 master init + explicit contexts
- Expected:
  - FIPS ctx: SHA256 fetch succeeds; MD5 fetch fails
  - CURRENT ctx: MD5 fetch succeeds (if legacy provider available)
  - DEFAULT ctx: prefers FIPS for SHA256, falls back for non-FIPS algorithms
  - master init DEFAULT: SSL_CTX_new(TLS_method()) works and uses Prefer-FIPS routing via default libctx
```
