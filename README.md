
# J-Popcon Sponsor Wheel Template

Dette er en sponsor-wheel http-template til CasparCG, designet for J-Popcon. 

## Installation

1. Klon dette repository til din lokale maskine.
2. Naviger til projektmappen og installer dependencies:

```bash
npm install
```

3. Byg projektet med webpack:

```bash
npm run build
```

4. Kopier de genererede filer fra `dist/` mappen til CasparCG's template-mappe (som specificeret i din `casparcg.config`).

## Brug

Gør brug af din favorit CasparCG client, dog anbefales det at bruge [SuperConductor](https://github.com/SuperFlyTV/SuperConductor).

Template dataen skal være i JSON format og følge denne struktur:

```json
{
    "height": 100,
    "bottom": 50,
    "background": "transparent",
    "speed": 1
}
```

Hvor `height` er højden på templaten i pixels, `bottom` er afstanden fra bunden af skærmen i pixels, `background` er baggrundsfarven i html-format (f.eks. "transparent" eller "white"), og `speed` er hastigheden på animationen (1 er normal hastighed).

Til SuperConductor er der specificeret GDD, så denne data let kan sættes i interfacet.

## Udvikling

For at starte en udviklingsserver med hot-reloading, kør:

```bash
npm start
```

## Licens

Selve templaten er licenseret under AGPL v3.0 License. Se [LICENSE](LICENSE) for mere information.

Logoer fra sponsorer er trademarked og copyrightet af diverse virksomheder.

Derudover gøres det brug af [GSAP](https://gsap.com/) til animationer, som er licenseret under [Standard License](https://gsap.com/community/standard-license/).
