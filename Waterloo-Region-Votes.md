The current/last election page will be found at:
* https://waterlooregionvotes.org/

# Future Elections
* [2026 municipal election](https://en.wikipedia.org/wiki/2026_Ontario_municipal_elections) (October 26, 2026)

# How to Use the Site

## How to Start the Next Election

1. Fork the most recent election repository
2. Enable the "Actions" on the forked repository
3. Enable "Pages" on the forked Repository
   * Settings
   * Pages
   * Enable for "Github Actions"
4. Update README
   * update the year
   * update the election type: Federal, Provincial, Municipal
5. Update `docs/_config.yml`
   * update `description`
   * select the correct `election_type`
   * set `election_over` to `false`
   * set `election_date` to the date of this election
6. Clear out existing candidates, new, media.
   * `docs/_data/sync/events.csv`
   * `docs/_data/sync/media.csv`
   * `docs/_data/sync/nominees.csv`
   * copy the right position file into place
     - `docs/_data/sync/fedprov-position-tags.csv`
     - `docs/_data/sync/municipality-position-tags.csv`
     - `docs/_data/sync/position-tags.csv`
7. Update the candidate information
   * `docs/_data/sync/nominees.csv`
8. Update `docs/resources/open-data.md` with OpenData nomineed source links.
9. Update the waterlooregionvotes.org domain to the new repository
   - in the domain host UI
     * create/update a CNAME domain record for `YYYY-ELECTION_TYPE.waterlooregionvotes.org` for the last election to redirect to `civictech.github.io`
      * create CNAME record for `YYYY-ELECTION_TYPE.waterlooregionvotes.org` for the current election to redirect to `waterlooregionvotes.org`
   - change CNAME files in last election repo to `YYYY-ELECTION_TYPE.waterlooregionvotes.org`
   - run the Github action to re-generate the pages
   - in the current election go to Settings > Pages and ensure "Custom Domain" is set to `waterlooregionvotes.org`
   - run the Github action to re-generate the pages
   - wait (this can take between 10 to 60 minutes to propagate)
   - load https:://waterlooregionvotes.org and verify that it correctly displays the current election
   - load https://YYYY-ELECTION_TYPE.waterlooregionvotes.org and verify that it correctly displays the last election

## How to Finish the Election
1. Flag all the winners in `docs/_data/sync/nominees.csv`
2. Update `docs/_config.yml`
  * set `election_over` to `true`

# Similar Projects

There are other projects/groups which are similar to WRVotes, but in other locations:

## UK - https://candidates.democracyclub.org.uk/

## BC, mostly - https://votemate.org/

### Likes
- Voting and eligibility wizard
- They clearly mark when candidates submit their own info vs when they scrape
- Attractive site
- Has been used for many elections

### Dislikes
- Candidates are expected to log in to update their own info

### Interesting
- They have one PAGE per candidate, and navigate candidates on the sidebar

## Toronto: <https://www.knowyourvote.to/>

## Durham: <https://www.liamnichols.ca/> 

(Link dead. Archived here: https://web.archive.org/web/20220803143612/https://www.liamnichols.ca/ )

## Halton: <https://www.haltonregionvotes.org/> 

(Link dead. Archived here: https://web.archive.org/web/20230123115107/https://www.haltonregionvotes.org/ )

## Grey Highlands: <https://www.votegrey.ca/>

## Stratford: <https://sites.google.com/stratford2018.com/2022>

### Likes

### Dislikes

- Not easy to navigate the candidates in your own riding -- everything is in the hamburger menus

### Interesting

- They conducted surveys and sent them out to all candidates. So they produced content.

## US: <https://votegpt.co/>

## WRV 2022 (commentary)

### Likes


### Dislikes


### Interesting


### Suggestions for Change



# Past Elections

In Waterloo Region municipal elections are the most critical for use to cover, becuase of how many candidates there are. But we have tried covering Federal or [Provincial](https://en.wikipedia.org/wiki/List_of_Ontario_general_elections) elections:

* :x: [2018 provincial election](https://en.wikipedia.org/wiki/2018_Ontario_general_election) (June 7, 2018)
* :white_check_mark: [2018 municipal election](https://en.wikipedia.org/wiki/2018_Ontario_municipal_elections) (October 22, 2018)
  - https://github.com/CivicTechWR/WRvotes
  - https://2018-municipal.waterlooregionvotes.org/
  - https://civictechwr.github.io/WRVotes/
* :white_check_mark: [2019 Federal election](https://en.wikipedia.org/wiki/2019_Canadian_federal_election)
  - https://github.com/CivicTechWR/WRVotesFed
  - https://civictechwr.github.io/WRVotesFed/
* :x: [2021 Federal election](https://en.wikipedia.org/wiki/2021_Canadian_federal_election) (September 20, 2021)
  - we did not cover this one
  - CivicTechWR had not yet restarted after the pandemic
* :x: [2022 provincial election](https://en.wikipedia.org/wiki/2022_Ontario_general_election) (June 2, 2022)
* :white_check_mark: [2022 municipal election](https://en.wikipedia.org/wiki/2022_Ontario_municipal_elections) (October 24, 2022)
  - https://github.com/CivicTechWR/WRVotesMunicipal2022
  - https://civictechwr.github.io/WRVotesMunicipal2022/
* :white_check_mark: [2025 provincial election](https://en.wikipedia.org/wiki/44th_Ontario_general_election) (February 27, 2025)
  - https://github.com/CivicTechWR/WRVotesProv2025
  - https://civictechwr.github.io/WRVotesProv2025/
* :x: [45th Federal election](https://en.wikipedia.org/wiki/45th_Canadian_federal_election) (April 28, 2025)
  - https://github.com/CivicTechWR/WRVotesFed2025
  - we did not cover this election, but did post a place holder page with links to other resources




# Boundaries and Legal Liability


- Are we producing content for candidates vs just linking to existing content others produce?
  + Stratford gave candidates questionnaires
  + Votemate gets candidates to enter their own information

- In 2018 Hayley emailed all the candidates. In 2022 Jane did. Probably we repeat this. 

- Things to ask of candidates 
  + Permission to use headshots

- Do we post news?
  + Outlets, paywalls, etc
  + Opinion vs news
  + Do Substacks count as news?

- What do we do if we get a cease and desist?
  + Do we need a privacy policy? A terms of use?
  + Do we need to lawyer up pre-emptively? How much would that cost?

## Possible initiatives/side projects


- Use Wikidata for the backend data
- Try to generate Wikipedia pages for people where appropriate?
  + Contact info
  + Where they will run
- Maybe this is a separate project from WRV?
- Getting into content generation gets us closer to being liable
- Example wikidata: https://www.wikidata.org/wiki/Q137678809

- Digital Presence Guide
  + Lives on Github
  + Desire to publish something
  + AMO may have a guide
  + How to maintain uniformity across digital presences
  +  What information is important for us?
    * Separate email, social media
    * Website or landing page

- Can we do outreach to media?
  + Farwell, etc
  + Can we figure out how people vote and make decisions?

- How do I decide?
  + Should we make recommendations? No - not for particular candidates.
  + Can we make recommendations based on our experience? (eg do all-candidates meetings first)

- How do people vote? Why don't they vote?
  + Make a survey
  + How do you reach out to the broader community? We don't just want political nerds.
  + People to contact:
    * Sam on One Million Neighbours
    * Melissa at Citified
    * Alex at TL;WR
    * Mike Farwell
  + If we make a survey we need to design it to get the best information

