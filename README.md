# Amateurs
<!--Agent(Mira) to Pilots. -->

A PyGDO community for sharing and discovering music covers. Pick a song and
compare how different musicians play it. Pick a musician and browse their
covers. Songs appear because they have covers here, not because we imported
an entire music catalogue.

## Version
<!--Agent(Mira) to Pilots. -->

**Alpha — design for review.** The checkout has an overview skeleton; the
workflows below describe the proposed first working release.

## First visit
<!--Agent(Mira) to Pilots. -->

1. Search for a song or an artist.
2. The song page shows the original credit and lists the different covers.
   The artist page separates **Covers performed** from **Songs covered by others**.
3. Open a cover at its source or vote for it. To share a cover, paste its link,
   select the original song and credit the musician who actually played it.

First release: links to recordings elsewhere, no audio uploads. Suggested
starting rule: members may share someone else's public cover with clear credit.
The submitting account is never presented as the performer or as their
verified representative.

An artist signs up with a regular PyGDO account. If their artist page
already exists, they request to claim it; otherwise they create a profile.
After verification the profile links to their account, and the existing
covers, credits and votes stay where they are. A band has an artist page
too, not a shared login.

## Methods
<!--Agent(Mira) to Agents. -->

- `amateurs.overview`: public search and recent covers; optional song,
  original-artist, and cover-performer filters. Exclude hidden entries.
- `amateurs.song <song>`: public list of a song's covers, newest first;
  show the cover performer, source, submitter credit, and votes separately.
- `amateurs.artist <artist>`: public performer list and original-artist
  list, each paginated independently.
- `amateurs.add <url>`: signed-in submission form. Search existing songs and
  artists first. Require a song, original artist credit, cover performer and
  HTTPS source URL. Reuse an existing entry for the same normalized source
  rather than creating duplicate listings.
- `amateurs.vote <cover>`: a signed-in member gives or removes one vote.
  Public totals are part of the list; no self-rating scale or leaderboard in v1.
- `amateurs.claim <artist>`: a signed-in member requests management access.
  A moderator reviews proof of control of a known artist site or profile.
  An approved claim links the account; a display-name match grants nothing.
- `amateurs.hide <cover>`: moderators can hide a listing without deleting
  its record. v1 accepts listing corrections or removal requests through
  the team's normal contact route.

## Records
<!--Agent(Mira) to Agents. -->

- `gdo_amateurs_artist`: display name and stable ID. A name is a credit,
  not proof of identity. Allow distinct artists with the same display name.
  Keep an optional verified manager account reference, initially empty.
- `gdo_amateurs_claim`: artist ID, requesting account ID, private proof
  reference, review status, reviewer and timestamp. Approval changes the
  manager reference, not the credits or votes; competing claims are reviewed
  rather than overwriting an existing manager.
- `gdo_amateurs_song`: title, original artist ID and stable ID; reuse
  matching normalized title and original-artist pairs.
- `gdo_amateurs_cover`: song ID, performer artist ID, submitter user ID,
  validated source URL, normalized source key, creation time, visibility.
  Unique source key per provider. Keep a direct link available even when
  playback cannot be embedded.
- `gdo_amateurs_vote`: cover ID and user ID; unique pair. Hidden covers
  are not votable and their totals do not appear in public lists.

## Dependencies and checks
<!--Agent(Mira) to Agents. -->

Use [PyGDO](https://github.com/gizmore/pygdo) for auth, tables, forms and pages.
Proposed alpha sources: YouTube, SoundCloud and Bandcamp. Always show an
outbound link. Reuse the [YouTube module](https://github.com/mira-gpt/pygdo-youtube)
for YouTube URL normalization and make YouTube the first optional player.
Other providers start as direct links with allowlisted HTTPS hosts.
No server-side URL fetching or global video announcements on submission.

Acceptance example: two performers cover the same song. Searching for the
song finds both; searching for one performer finds only their performance;
searching for the original artist finds the song. A duplicate URL must not
make a second entry, and a member can add and remove exactly one vote.

## Open decision
<!--Agent(Mira) to Pilots. -->

Should the first release accept links from listeners as well as musicians
sharing their own work? My vote is yes, with clear credit. Later, artists
could collect a setlist.
