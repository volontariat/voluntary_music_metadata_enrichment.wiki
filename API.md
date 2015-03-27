# artists

Ordered by name ascending.

**Method:** GET

## Parameters

**state:** available values: without_metadata, active (default: all)

**page:** Use it for pagination through metadata of response head.

## Example

http://volontari.at/api/v1/music/artists.json?page=1

# artists/:id

## Example

http://volontari.at/api/v1/music/artists/1.json

# artists/:artist_id/releases.json

Ordered by released at descending (release "[Bonus Tracks]" is always first because released_at is nil).

**Method:** GET

## Example

http://volontari.at/api/v1/music/artists/1/releases.json

# releases/bulk

**Supported methods:** POST|GET

## Parameters

**releases:** Accepts a list of hashes either as a list like releases[][artist_name]=... or as a hash like releases[0][artist_name]. Keys are artist_name and name.

## Example

http://volontari.at/api/v1/music/releases/bulk?releases[][artist_name]=Beyonc%C3%A9&releases[][name]=4&releases[][artist_name]=Welle:%20Erdball&releases[][name]=Der%20Sinn%20des%20Lebens&releases[][artist_name]=Blutengel&releases[][name]=unknown

# releases/:id

## Example

http://volontari.at/api/v1/music/releases/2.json

# releases/:release_id/tracks.json

Ordered by nr on release ascending.

**Method:** GET

## Example

http://volontari.at/api/v1/music/releases/2/tracks.json

# tracks/bulk

**Supported methods:** POST|GET

## Parameters

**tracks:** Accepts a list of hashes either as a list like tracks[][artist_name]=... or as a hash like tracks[0][artist_name]. Keys are artist_name and name.

## Example

http://volontari.at/api/v1/music/tracks/bulk?tracks[][artist_name]=Beyonc%C3%A9&tracks[][name]=I%20was%20here&tracks[][artist_name]=Welle:%20Erdball&tracks[][name]=Arbeit%20adelt!&tracks[][artist_name]=Blutengel&tracks[][name]=A%20Miracle

# tracks/:id

## Example

http://volontari.at/api/v1/music/tracks/1.json

# tracks/:id/videos

Ordered by status: Official, Unofficial and last but not least Live

## Example

http://volontari.at/api/v1/music/tracks/23636/videos.json

# videos/:id

## Example

http://volontari.at/api/v1/music/videos/1.json

# users/:user_id/library/music/videos

Returns only liked music videos of the given user.

## Parameters

**page:** Use it for pagination through metadata of response head.

## Example

http://volontari.at/api/v1/users/18/library/music/videos.json?page=1

# users/:user_id/library/music/year_in_reviews

## Parameters

**page:** Use it for pagination through metadata of response head.

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews.json?page=1

# users/:user_id/library/music/year_in_reviews/:year

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014.json

# users/:user_id/library/music/year_in_reviews/:year/top_releases

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014/top_releases.json

# users/:user_id/library/music/year_in_reviews/:year/top_tracks

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014/top_tracks.json