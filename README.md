# nexus-registry

nexus-mini платформын app store registry — **статик, гарын үсэгтэй** индекс.
Сервер код байхгүй: `index.json` + `index.json.sig`-ийг raw URL-аар татна.

- Индекс: `https://raw.githubusercontent.com/gerege-systems/nexus-registry/main/index.json`
- Нийтийн түлхүүр (Ed25519, base64): `zCzgMubR/3snvVZsrkCAZGoWd44xGI+p5W6cDO2I05U=` — nexus-mini цөмд default-оор суусан.

## Модуль нийтлэх

1. Модулийнхоо дистрибуц дээр `make manifest MOD=<short_id> > manifests/<short_id>.json` — манифест кодоос үүснэ, гараар бичихгүй.
2. Энэ репод `manifests/<short_id>.json` нэмж/шинэчилж PR илгээнэ. Модулийн код нь `go_module` замаар (таны Git репо, tag-тай) татагдана — энд код хадгалахгүй.
3. Maintainer `index.json`-ийг бүтээж гарын үсэглэнэ:
   `go run github.com/gerege-systems/nexus-mini/backend/cmd/nexus-registry@latest build -manifests manifests -key ~/.secrets/nexus-registry.key -out .`
4. Хэн ч: `go run github.com/gerege-systems/nexus-mini/backend/cmd/nexus@latest add <short_id>` — дистрибуцдаа нэмнэ.

## Өөрийн registry

Энэ репог хуулж, `nexus-registry keygen`-ээр түлхүүр үүсгээд өөрийн raw URL + нийтийн түлхүүрээ
дистрибуцийн env-д (`REGISTRY_URL`, `REGISTRY_KEYS`) заана. Private key-г репод хэзээ ч оруулахгүй.

## Дүрэм (PR шалгалт)

`index.json`-д орохын тулд манифест `registry.Manifest.Validate()`-ийг давна: id `a.b.c`, short_id `[a-z][a-z0-9_]{1,31}`,
semver, permission код `short_id.` prefix-тэй, цэсний зам `/short_id/...`, давхардалгүй.
