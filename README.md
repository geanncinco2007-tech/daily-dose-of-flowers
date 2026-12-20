# Daily dose of flowers

A responsive, single-page digital flower website. Visitors can choose from 20 watercolor botanical flower illustrations, customize a bouquet, write a personal note, preview it, and share it with a link.

## Flower collection
Daisy, Rose, Tulip, Sunflower, Lily, Peony, Carnation, Chrysanthemum, Hydrangea, Orchid, Iris, Poppy, Lavender, Marigold, Camellia, Magnolia, Zinnia, Anemone, Daffodil, and Cosmos.

## Hosting
This is a static website. Upload `index.html` and `README.md` to the root of the GitHub repository connected to Vercel. Vercel should deploy the committed update automatically.

The 20 watercolor flower illustrations are embedded in `index.html` as transparent cutouts, so no separate image folder is required. The bouquet preview layers the selected flower artwork over illustrated stems and wrapping, and the daily featured flower uses a fallback image if a browser cannot load the selected illustration. Google Fonts are loaded online; the website otherwise runs as a static page.
