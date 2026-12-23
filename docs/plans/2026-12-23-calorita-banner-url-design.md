# Calorita banner destination

## Decision

Change only the floating Calorita banner's outbound destination to
`https://calorita.app/`. Keep the banner's language detection and presentation
unchanged, and leave RickAndMortyDle canonical URLs, sitemap entries, and
metadata untouched.

## Rationale

Replacing the existing destination directly is the smallest change and avoids
introducing configuration for a single link.

## Validation and release

Build the frontend to validate the change. Commit the update and deploy through
the repository's existing Vercel production workflow.
