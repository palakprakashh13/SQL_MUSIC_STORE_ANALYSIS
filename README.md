# SQL_MUSIC_STORE_ANALYSIS
This SQL Music Store Analysis repository teaches you how to query a relational music store database with SQL (specifically using PostgreSQL and pgAdmin 4) to answer business growth and customer behavior questions—such as identifying top-spending customers, best-selling tracks or genres, and sales patterns across regions.

The schema diagram in the README.md (MusicDatabaseSchema.png) shows how a real-world digital storefront is structured around two main areas:

Catalog & Playlists: Artist → Album → Track (linked to Genre, MediaType, and PlaylistTrack / Playlist) tracks what music exists and how it is grouped.

Sales & Operations: Employee → Customer → Invoice → InvoiceLine connects support representatives, buyers, order totals, and individual line items (UnitPrice, Quantity).
