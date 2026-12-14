### Fixed
- **Soulseek searches for titles with an apostrophe find results again.** The search text dropped apostrophes, so "L'apprenti épouvanteur" was sent as "Lapprenti", a word no file name contains. It now splits at the apostrophe and leaves out the one-letter part, so the same search sends "apprenti épouvanteur".
