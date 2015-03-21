# releases/#bulk

**Supported methods:** POST|GET

## Parameters

**releases:** Accepts a list of hashes either as a list like releases[][artist_name]=... or as a hash like releases[0][artist_name]. Keys are artist_name and name.

## Example

http://volontari.at/api/v1/music/releases/bulk?releases[][artist_name]=Beyonc%C3%A9&releases[][name]=4&releases[][artist_name]=Welle:%20Erdball&releases[][name]=Der%20Sinn%20des%20Lebens&releases[][artist_name]=Blutengel&releases[][name]=unknown

# tracks/bulk

**Supported methods:** POST|GET

## Parameters

**tracks:** Accepts a list of hashes either as a list like tracks[][artist_name]=... or as a hash like tracks[0][artist_name]. Keys are artist_name and name.

## Example

http://volontari.at/api/v1/music/tracks/bulk?tracks[][artist_name]=Beyonc%C3%A9&tracks[][name]=I%20was%20here&tracks[][artist_name]=Welle:%20Erdball&tracks[][name]=Arbeit%20adelt!&tracks[][artist_name]=Blutengel&tracks[][name]=A%20Miracle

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

# users/:user_id/library/music/year_in_reviews/:year.json

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014.json


# users/:user_id/library/music/year_in_reviews/:year/top_releases.json

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014/top_releases.json

# users/:user_id/library/music/year_in_reviews/:year/top_tracks.json

## Example

http://volontari.at/api/v1/users/18/library/music/year_in_reviews/2014/top_tracks.json