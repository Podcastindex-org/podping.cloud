## TOKEN

  Publisher name: {{PUBLISHER_NAME}}
  Auth token:     {{TOKEN}}

Please keep this token private.  If it's ever exposed, let us know and we will rotate it.

## SENDING A PODPING

When a feed changes, send an HTTP GET request to https://podping.cloud/ with the feed URL in the "url" query parameter. Every request needs two headers:

  Authorization: {{TOKEN}}
      (the token alone, with no "Bearer" prefix)
  User-Agent: {{PUBLISHER_NAME}}/1.0
      (any descriptive value; requests without a User-Agent are rejected)

### Example:

```
  curl -G "https://podping.cloud/" \
    -H "Authorization: {{TOKEN}}" \
    -H "User-Agent: {{PUBLISHER_NAME}}/1.0" \
    --data-urlencode "url=https://feeds.example.org/podcast/rss"
```

## OPTIONAL PARAMETERS

reason - why the feed changed. Defaults to "update".
  update:   general feed update, such as a new episode or edited metadata
  live:     a live stream (<podcast:liveItem>) has started
  liveEnd:  a live stream has ended

medium - what kind of content the feed holds. Defaults to "podcast".
  podcast
  music
  video
  film
  audiobook
  newsletter
  blog
  publisher
  course

  Each also has a list form with a trailing "L" (for example podcastL or musicL) for feeds that list other feeds.

### Example of a live stream starting:

```
  curl -G "https://podping.cloud/" \
    -H "Authorization: {{TOKEN}}" \
    -H "User-Agent: {{PUBLISHER_NAME}}/1.0" \
    --data-urlencode "url=https://feeds.example.org/livestream/rss" \
    --data-urlencode "reason=live" \
    --data-urlencode "medium=music"
```

## RESPONSES

  200 "Success!"  the podping was accepted and queued
  401             the Authorization or User-Agent header is missing, or the token isn't valid
  400             the url parameter is missing or doesn't start with http:// or https://

## GUIDELINES

  - Send one podping per feed only when that feed actually changes. Don't send them on a timer or for feeds that haven't changed.
  - URL-encode the feed URL, and use the exact URL that appears in the podcast directories.
  - More detail on reasons and mediums: https://github.com/Podcastindex-org/podping-hivewriter#podping-reasons

Reach out if you have issues.  Mastodon (podcastindex.social) is the best place to get support.