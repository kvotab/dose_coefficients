# Dose Coefficients

Committed equivalent and effective dose coefficients for members of the public,
by age at intake, for ingestion and inhalation of radionuclides, calculated in
the browser with the ICRP's own models: the ICRP 60 system of Publications
56–72 (the values compiled in Publication 119), or the ICRP 103 system of
Publication 158 and its Parts 2 and 3. Also dose rate coefficients for external
exposure to radionuclides in air, water and soil, as Federal Guidance Reports
12 and 15 calculate them, the dose from radon and thoron at home, and the
detriment-adjusted risk coefficients.

**On the web:** <https://kvotab.se/dose_coefficients.html>

This repository holds Dose Coefficients on its own: the page
`dose_coefficients.html` and its folder `dose_coefficients/`, with the files of
the site that they use, at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/dose_coefficients.html>.
[dose_coefficients/README.md](dose_coefficients/README.md) says more: what is
in the folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
