<img src="icon.svg" alt="" width="64">

# Open Source Design

Remakes of interface designs I like, rebuilt from scratch with credit to the original designers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="canal-street/preview-night.webp">
  <img src="canal-street/preview.webp" alt="A row of old Japanese shops along a canal, drawn in fine line, with people passing under parasols and a boat on the water" width="720">
</picture>

| Piece | What it is | Design by |
| --- | --- | --- |
| [Canal street](canal-street/) | A street of old Japanese shops in line art that lives a day and a night every thirty seconds | [Dhruv](https://x.com/dhruvtwt_/status/2119845363058426066) |
| [ASCII sea](ascii-sea/) | A chat box over a sea of animals made of typed characters | Sharks: [@stackedlol](https://x.com/stackedlol/status/2112257760628986188)<br>Turtles: [Marko Vineli](https://x.com/handsher_NGU/status/2114499451918197060) |
| [Liquid metal button](liquid-metal-button/) | A send button ringed with flowing chrome | [Brett](https://x.com/BrettFromDJ/status/2002114751078543846) |
| [Effort slider](effort-slider/) | A slider with a brain for a thumb, and a galaxy past Max | [Ozzy](https://x.com/ozzyxs1a/status/2107523169649389677) |
| [Finder tree](finder-tree/) | A file browser whose folders grow on a mossy branch | [Finn Taylor](https://x.com/FinnoTaylor/status/2112286571999428676) |
| [Doze features](doze-features/) | A list of features that plays itself beside a panel of dots | [Shlok Negi](https://x.com/shlok776/status/2118702944694509637) |
| [Contribution palettes](contribution-palettes/) | A contribution graph in twelve palettes, each sweeping across the year | [Pratyush](https://x.com/Pratyusshmd/status/2116803580011429957) |

## Run it

Each piece is plain HTML, CSS and JavaScript, with nothing to install or build. With [Bun](https://bun.sh):

```sh
cd canal-street
bun dev
```

For the gallery page with all seven, serve this folder and open http://localhost:8000:

```sh
python3 -m http.server
```

## Credits

The designs belong to the people linked above. The code here is a separate version of each and includes none of theirs. Some measurements, colours and words were read from their videos; [Third-party notices](THIRD-PARTY.md) says which, and lists the icons and type.

## License

[MIT](LICENSE), for the code only.
