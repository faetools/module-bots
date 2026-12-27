Import the module in the site's configuration. Everything under `params` is optional:

```yaml
module:
  imports:
    - path: github.com/faetools/module-bots
params:
  ads:
    - network: google.com
      publisherID: pub-XXXXXXXXXXXXXXXX
      relationship: DIRECT
      type: f08c47fec0942fa0
  ai:
    allow:
      - video
    block:
      - text
```

- `ads` has a line of `ads.txt` each. Without any, the file says that no advertising partner is authorized.
- `ai` allows and blocks kinds of files: `text`, `images`, `audio`, `video` and `code`. Text and code are allowed unless blocked, the others blocked unless allowed. [`data/ai/extensions.yml`](data/ai/extensions.yml) lists the file extensions of each kind.

A page stays out of the sitemap with this in its front matter:

```yaml
sitemap:
  filename: ""
```
