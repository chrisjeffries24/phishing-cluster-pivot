# phishing-cluster-pivot

A small, passive way to turn a few suspect domains into the rest of a phishing cluster. It never connects to the suspect sites. Every lookup goes to a third party:

- RDAP (rdap.org) for registration date, registrar and name servers
- DNS over HTTPS (Cloudflare) for current records
- Certificate transparency (Cert Spotter) for certificate timing
- The public search index of urlscan.io, to find other sites serving the same files

It saves every raw reply with a capture time, scores each domain against the seeds (registered in the same minutes, same registrar, same name servers, certificates in the same minutes, shared kit files), and writes `iocs.csv` and `results.json`. A lookup that fails is reported as a failure, never as "nothing found". Cloudflare addresses are not treated as indicators, because thousands of unrelated sites share them.

Python 3.9+, standard library only.

## Use

```
python pivot.py --seed a.example --seed b.example \
    --kit-file assets/css/login.css --kit-hash <sha256 of a kit file> \
    --copied-hash <sha256 of a file copied from the real site> \
    --compare lookalike.example --official realbank.example --out out
```

- `--seed` a suspect domain (repeat for more)
- `--kit-file`, `--kit-hash` a file path or SHA-256 that belongs to the kit, to find other sites using it
- `--copied-hash` a hash of a file taken from the real site; searched, but never listed as an indicator
- `--compare` a look-alike you want tested against the cluster
- `--official` the brand's real domain, so its own pages are never listed as suspects

`example/` holds the output for case 0508, a three-domain cluster serving a copy of a bank login page: https://blackhatandco.com/case-teams-names-bank-kit.html

## Limits

- It finds only what has already been scanned or logged by those services. A cluster can be bigger than the output.
- Low scores mean "not linked on these signals", not "innocent".
- urlscan and Cert Spotter apply rate limits; the script pauses between calls and retries once or twice.
- Use it on public data only, and do not open the domains it lists.

## Licence

MIT.
