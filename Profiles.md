Profiles are a powerful feature. They allow someone to share their encoding setup with anyone else by simply posting a [gist](https://gist.github.com/). Profiles allow someone to define every command line setting that someone can use.

[Built-in Profiles](https://github.com/NMMES/nmmes-cli/tree/master/src/profiles):
- anime: This preset should only be used when coming from very high quality 10 bit or lossless encodes. This is because this preset specifies a bit depth of 10, so if you try to use this on an 8 bit source you aren't going to get the absence of color banding like you would get with a 10 bit or lossless source.
- archive: A great preset for if your just want to store videos.

### Example usage
Using a built-in profile:
```bash
nmmes ~/videos-to-convert/video.mkv --profile anime
```

Using an external profile via a URL:
```bash
nmmes ~/videos-to-convert/video.mkv --profile https://raw.githubusercontent.com/NMMES/nmmes-cli/master/src/profiles/archive.json
```