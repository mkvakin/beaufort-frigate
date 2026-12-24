# Beaufort's frigate

Drag the wind from force 0 to force 12 and watch a Royal Navy frigate give up her sails, one step at a time. The sea, the sky and the ship's motion change with the wind.

**Open it: https://mkvakin.github.io/beaufort-frigate/**

![The frigate at force 7, with her topgallant sails furled and two reefs in the topsails](preview.png)

## The idea

Francis Beaufort had no reliable wind gauge in 1805, so he used the ship as one. From force 0 to 4 a frigate sets every sail and the wind is read from her speed. From force 5 to 9 it is read from the most sail she can carry while chasing close to the wind. At force 12 she can carry none.

## Using it

- Drag the slider, click a gunport, or use the arrow keys.
- Red marks a sail to furl, yellow a sail to reef, and green a sail to set.
- Point at a sail, or tap it, to see its name and state.
- Turn on the sound to hear the wind build.
- Add a number to the link to open at that force, for example `#9`.

## Sources and liberties

- The quoted wording is the Admiralty's table as [The Life-boat journal](https://lifeboatmagazinearchive.rnli.org/volume/01/04/on-the-force-of-the-wind?page=94) printed it in the 1850s.
- Wind speeds and wave heights are the modern [Met Office](https://weather.metoffice.gov.uk/guides/coast-and-sea/beaufort-scale) figures.
- The table leaves the smallest sails to the captain ("&c."), so the moments when the jibs and the spanker come in are an interpretation.
- Canvas percentages are measured from the drawing.

## Running it locally

Open `index.html` in a browser. The whole app is that one file, with no build step. Only the fonts load from the network.

## License

Beaufort's frigate is free software under the MIT License. You may use, copy, change and share it. See the `LICENSE` file.

## Support

Beaufort's frigate is free. If you enjoyed it, you can [buy me a coffee](https://buymeacoffee.com/mkvakin) or [sponsor me on GitHub](https://github.com/sponsors/mkvakin). The **Sponsor** button at the top of this page offers both.
