# APSB26-92-cwygaon-patches

Adobe Commerce / Magento Open Source **2026-08-001 Isolated security patches
(August 2026, [APSB26-92](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-40380))**
converted from Adobe's monolithic project-root patches into per-package patches
for [cweagans/composer-patches](https://github.com/cweagans/composer-patches).

All paths inside the patch files are relative to each package's install
directory (`vendor/<vendor>/<package>`), so they apply with the default `-p1`.

> **These patches are cumulative.** The August 2026 Isolated patches build on
> the July 2026 ones. Apply the matching
> [July 2026 patches](https://github.com/qoliber/2026-07-001-CE-cweagans-patches)
> first, then these. Within a release line you must also already be on the
> latest security-only patch release (`-p`) — see the
> [Adobe KB article](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-40380).

## Supported versions

| Magento / Adobe Commerce | Directory | Patch sets |
|---|---|---|
| 2.4.6-p15 | `2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/` | `142p10-2026-08-001-B2B`, `152p5-2026-08-001-B2B`, `246p15-2026-08-001-CE`, `246p15-2026-08-001-EE` |
| 2.4.7-p10 | `2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/` | `142p10-2026-08-001-B2B`, `152p5-2026-08-001-B2B`, `247p10-2026-08-001-CE`, `247p10-2026-08-001-EE` |
| 2.4.8-p5 | `2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/` | `153-2026-08-001-B2B`, `248p5-2026-08-001-CE`, `248p5-2026-08-001-EE` |
| 2.4.9 | `2-4-9-aug-2026/2.4.9_aug_2026/` | `153-2026-08-001-B2B`, `249-2026-08-001-CE`, `249-2026-08-001-EE` |

B2B patch sets are named after the B2B extension version they target
(e.g. `142p10` = B2B 1.4.2-p10, `152p5` = B2B 1.5.2-p5, `153` = B2B 1.5.3) —
pick the one matching the `magento/extension-b2b` version installed in your
project. The B2B sets shipped by Adobe for multiple Magento versions are
byte-identical; they are kept under each Magento version directory for
convenience.

Adobe also publishes August Isolated patches for the Extended Support lines
2.4.5-2026-jul and 2.4.4-2026-jul. Those are out of scope for this repository.

## Usage

1. Copy the patch-set directory (or directories) for your Magento version into
   your project, e.g. into `patches/`:

   ```bash
   cp -r 2-4-9-aug-2026/2.4.9_aug_2026/249-2026-08-001-CE <your-project>/patches/
   ```

2. Merge the matching snippet below into the `extra` section of your project's
   `composer.json` (adjust the paths if you copied the files elsewhere).
   Keep the July entries in place alongside them — both are needed.
   Recommended safety flag:

   ```json
   "extra": {
       "composer-exit-on-patch-failure": true
   }
   ```

3. Re-install the affected packages so the patches get applied
   (cweagans/composer-patches does not re-patch already installed packages):

   ```bash
   composer reinstall magento/magento2-base 'magento/module-*'
   ```

   or simply remove `vendor/` and run `composer install`.

4. Recompile and redeploy as usual (`bin/magento setup:di:compile`,
   `bin/magento setup:static-content:deploy`, cache flush) — the patches change
   `etc/module.xml`, `etc/di.xml` and a `lib/web` JavaScript file.

## Important notes

- **`lib/web/underscore.js` (CE patch)**: Adobe's original patch modifies this
  file at the *project root*. composer-patches cannot patch the root package, so
  the hunk is applied to the `magento/magento2-base` package instead, where the
  file also lives. Because `magento2-base` is copied into the project root at
  install time, reinstall that package (`composer reinstall magento/magento2-base`)
  and then confirm the project-root `lib/web/underscore.js` actually carries the
  fix before deploying static content.

- **`vendor/bin/patch-status` (CE patch)**: Adobe's original patch also ships
  `vendor/bin/patch-status`, a single-file PHP reporting tool used by Adobe to
  detect applied security patches. It is not a security fix and cannot be
  delivered through composer-patches (it lives outside any package), so it is
  intentionally omitted. All actual security fixes are included. If you rely on
  that tool, take it from Adobe's original archive.

- **File-mode-only changes** (e.g. `module-company/etc/di.xml` in the B2B 1.5.2-p5
  patch, `100755` → `100644`) are preserved as git extended headers; `git apply`
  (used first by cweagans/composer-patches) handles them, `patch(1)` ignores
  them harmlessly.

- **`etc/di.xml` in `magento/module-company`** is touched by both the July and
  the August B2B patch. Applying them out of order will fail — apply July first.

## composer.json snippets

### 2.4.6-p15 — 142p10-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/142p10-2026-08-001-B2B/`](2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/142p10-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "142p10-2026-08-001-B2B security patch": "patches/142p10-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "142p10-2026-08-001-B2B security patch": "patches/142p10-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.6-p15 — 152p5-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/152p5-2026-08-001-B2B/`](2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/152p5-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "152p5-2026-08-001-B2B security patch": "patches/152p5-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "152p5-2026-08-001-B2B security patch": "patches/152p5-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.6-p15 — 246p15-2026-08-001-CE (Magento Open Source / Adobe Commerce (CE))

Patch files: [`2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/246p15-2026-08-001-CE/`](2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/246p15-2026-08-001-CE/)

```json
{
    "patches": {
        "magento/magento2-base": {
            "246p15-2026-08-001-CE security patch": "patches/246p15-2026-08-001-CE/magento_magento2-base.patch"
        },
        "magento/module-cms": {
            "246p15-2026-08-001-CE security patch": "patches/246p15-2026-08-001-CE/magento_module-cms.patch"
        },
        "magento/module-customer": {
            "246p15-2026-08-001-CE security patch": "patches/246p15-2026-08-001-CE/magento_module-customer.patch"
        },
        "magento/module-review": {
            "246p15-2026-08-001-CE security patch": "patches/246p15-2026-08-001-CE/magento_module-review.patch"
        }
    }
}
```

### 2.4.6-p15 — 246p15-2026-08-001-EE (Adobe Commerce (EE))

Patch files: [`2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/246p15-2026-08-001-EE/`](2-4-6-p15-aug-2026/2.4.6-p15_aug_2026/246p15-2026-08-001-EE/)

```json
{
    "patches": {
        "magento/module-gift-registry": {
            "246p15-2026-08-001-EE security patch": "patches/246p15-2026-08-001-EE/magento_module-gift-registry.patch"
        }
    }
}
```

### 2.4.7-p10 — 142p10-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/142p10-2026-08-001-B2B/`](2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/142p10-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "142p10-2026-08-001-B2B security patch": "patches/142p10-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "142p10-2026-08-001-B2B security patch": "patches/142p10-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.7-p10 — 152p5-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/152p5-2026-08-001-B2B/`](2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/152p5-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "152p5-2026-08-001-B2B security patch": "patches/152p5-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "152p5-2026-08-001-B2B security patch": "patches/152p5-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.7-p10 — 247p10-2026-08-001-CE (Magento Open Source / Adobe Commerce (CE))

Patch files: [`2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/247p10-2026-08-001-CE/`](2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/247p10-2026-08-001-CE/)

```json
{
    "patches": {
        "magento/magento2-base": {
            "247p10-2026-08-001-CE security patch": "patches/247p10-2026-08-001-CE/magento_magento2-base.patch"
        },
        "magento/module-cms": {
            "247p10-2026-08-001-CE security patch": "patches/247p10-2026-08-001-CE/magento_module-cms.patch"
        },
        "magento/module-customer": {
            "247p10-2026-08-001-CE security patch": "patches/247p10-2026-08-001-CE/magento_module-customer.patch"
        },
        "magento/module-review": {
            "247p10-2026-08-001-CE security patch": "patches/247p10-2026-08-001-CE/magento_module-review.patch"
        }
    }
}
```

### 2.4.7-p10 — 247p10-2026-08-001-EE (Adobe Commerce (EE))

Patch files: [`2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/247p10-2026-08-001-EE/`](2-4-7-p10-aug-2026/2.4.7-p10_aug_2026/247p10-2026-08-001-EE/)

```json
{
    "patches": {
        "magento/module-gift-registry": {
            "247p10-2026-08-001-EE security patch": "patches/247p10-2026-08-001-EE/magento_module-gift-registry.patch"
        },
        "magento/module-versions-cms": {
            "247p10-2026-08-001-EE security patch": "patches/247p10-2026-08-001-EE/magento_module-versions-cms.patch"
        }
    }
}
```

### 2.4.8-p5 — 153-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/153-2026-08-001-B2B/`](2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/153-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "153-2026-08-001-B2B security patch": "patches/153-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "153-2026-08-001-B2B security patch": "patches/153-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.8-p5 — 248p5-2026-08-001-CE (Magento Open Source / Adobe Commerce (CE))

Patch files: [`2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/248p5-2026-08-001-CE/`](2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/248p5-2026-08-001-CE/)

```json
{
    "patches": {
        "magento/magento2-base": {
            "248p5-2026-08-001-CE security patch": "patches/248p5-2026-08-001-CE/magento_magento2-base.patch"
        },
        "magento/module-cms": {
            "248p5-2026-08-001-CE security patch": "patches/248p5-2026-08-001-CE/magento_module-cms.patch"
        },
        "magento/module-customer": {
            "248p5-2026-08-001-CE security patch": "patches/248p5-2026-08-001-CE/magento_module-customer.patch"
        },
        "magento/module-review": {
            "248p5-2026-08-001-CE security patch": "patches/248p5-2026-08-001-CE/magento_module-review.patch"
        }
    }
}
```

### 2.4.8-p5 — 248p5-2026-08-001-EE (Adobe Commerce (EE))

Patch files: [`2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/248p5-2026-08-001-EE/`](2-4-8-p5-aug-2026/2.4.8-p5_aug_2026/248p5-2026-08-001-EE/)

```json
{
    "patches": {
        "magento/module-gift-registry": {
            "248p5-2026-08-001-EE security patch": "patches/248p5-2026-08-001-EE/magento_module-gift-registry.patch"
        },
        "magento/module-versions-cms": {
            "248p5-2026-08-001-EE security patch": "patches/248p5-2026-08-001-EE/magento_module-versions-cms.patch"
        }
    }
}
```

### 2.4.9 — 153-2026-08-001-B2B (Adobe Commerce B2B)

Patch files: [`2-4-9-aug-2026/2.4.9_aug_2026/153-2026-08-001-B2B/`](2-4-9-aug-2026/2.4.9_aug_2026/153-2026-08-001-B2B/)

```json
{
    "patches": {
        "magento/module-company-graph-ql": {
            "153-2026-08-001-B2B security patch": "patches/153-2026-08-001-B2B/magento_module-company-graph-ql.patch"
        },
        "magento/module-company": {
            "153-2026-08-001-B2B security patch": "patches/153-2026-08-001-B2B/magento_module-company.patch"
        }
    }
}
```

### 2.4.9 — 249-2026-08-001-CE (Magento Open Source / Adobe Commerce (CE))

Patch files: [`2-4-9-aug-2026/2.4.9_aug_2026/249-2026-08-001-CE/`](2-4-9-aug-2026/2.4.9_aug_2026/249-2026-08-001-CE/)

```json
{
    "patches": {
        "magento/magento2-base": {
            "249-2026-08-001-CE security patch": "patches/249-2026-08-001-CE/magento_magento2-base.patch"
        },
        "magento/module-cms": {
            "249-2026-08-001-CE security patch": "patches/249-2026-08-001-CE/magento_module-cms.patch"
        },
        "magento/module-customer": {
            "249-2026-08-001-CE security patch": "patches/249-2026-08-001-CE/magento_module-customer.patch"
        },
        "magento/module-review": {
            "249-2026-08-001-CE security patch": "patches/249-2026-08-001-CE/magento_module-review.patch"
        }
    }
}
```

### 2.4.9 — 249-2026-08-001-EE (Adobe Commerce (EE))

Patch files: [`2-4-9-aug-2026/2.4.9_aug_2026/249-2026-08-001-EE/`](2-4-9-aug-2026/2.4.9_aug_2026/249-2026-08-001-EE/)

```json
{
    "patches": {
        "magento/module-gift-registry": {
            "249-2026-08-001-EE security patch": "patches/249-2026-08-001-EE/magento_module-gift-registry.patch"
        },
        "magento/module-versions-cms": {
            "249-2026-08-001-EE security patch": "patches/249-2026-08-001-EE/magento_module-versions-cms.patch"
        }
    }
}
```
