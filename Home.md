site_name: CTWR Organization Documentation
repo_url: https://github.com/CivicTechWR/CTWR-Organization-Documentation

theme:
  name: material

plugins:
  - search
  - awesome-pages

nav:
  - Home: index.md
  - Location Solicitation: Location-Solicitation.md
  - Meeting Minutes: Meeting-Minutes.md
  - Organizational Account Info: Organizational-Account-Info.md
  - Speaker Invite: Speaker-Invite.md
  - Waterloo Region Votes: Waterloo-Region-Votes.md

markdown_extensions:
  - toc:
      permalink: true
  - admonition
  - pymdownx.details
  - pymdownx.superfences

use_directory_urls: false