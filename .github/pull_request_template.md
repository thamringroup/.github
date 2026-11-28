## Summary / Ringkasan

<!-- Briefly describe what changed and why. / Jelaskan secara singkat apa yang diubah dan alasannya. -->

## Checklist / Daftar Periksa

- [ ] **Package Manager:** Uses `pnpm` only (`pnpm-lock.yaml`; no `package-lock.json` or `npm`). / *Hanya menggunakan `pnpm` (`pnpm-lock.yaml`; tanpa `package-lock.json` atau `npm`).*
- [ ] **Lint & Format:** `pnpm lint` (Biome / `biome check .`) passes with 0 errors. / *`pnpm lint` (Biome / `biome check .`) lolos dengan 0 error.*
- [ ] **Typecheck, Tests & Build:** `pnpm typecheck`, `pnpm test`, and `pnpm build` pass cleanly (no `continue-on-error: true`). / *`pnpm typecheck`, `pnpm test`, dan `pnpm build` lolos tanpa `continue-on-error: true`.*
- [ ] **Security & Hygiene:** No hardcoded secrets, credentials, `.env` files, or sensitive/customer data committed. / *Tidak ada secret, kredensial, file `.env`, atau data sensitif/pelanggan yang di-commit.*

## Testing & Notes / Pengujian & Catatan

<!-- Verification commands run or related issue links. / Perintah verifikasi yang dijalankan atau tautan isu terkait. -->
