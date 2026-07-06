[Apple Music Track Downloader](https://apify.com/easyapi/apple-music-track-downloader?fpr=data)

An efficient Actor that downloads tracks from Apple Music and converts them to audio files. Perfect for music enthusiasts and content creators who need to process Apple Music tracks in bulk.

## 🎯 Features

- ✨ Downloads tracks from Apple Music URLs
- 🔄 Converts tracks to high-quality audio files (MP3/M4A/AAC)
- 📝 Preserves original metadata (artist, album, track name)
- 🗂 Organizes files with clean, standardized naming
- 💾 Stores files in KeyValueStore with public access URLs
- 📊 Provides detailed output dataset with track information

## 🔧 Input Configuration

The Actor accepts the following input:

```
{
	"urls": [
		"https://music.apple.com/cn/album/toxic-till-the-end/1771105914?i=1771105929"
	]
}
```

## 📦 Output Dataset

The Actor generates a detailed dataset containing:

- Apple Music source URL
- Track name
- Artist name
- Album name
- Stored file URL
- Download timestamp

## 💡 Use Cases

- Music library management
- Content creation and podcasting
- Music analysis and research
- Backup creation
- Playlist migration

## ⚠️ Important Notes

- Please ensure you have the right to download and use the music content
- Processing time may vary based on track length and quantity
- Respect Apple Music's terms of service and usage policies

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "appleMusicUrl": "https://music.apple.com/cn/album/toxic-till-the-end/1771105914?i=1771105929",
        "trackName": "toxic till the end",
        "artist": "ROSÉ",
        "album": "rosie",
        "storedFileUrl": "https://api.apify.com/v2/key-value-stores/1QNnsfyyiRvaWgZkx/records/ROS_-toxic_till_the_end.mp3",
        "downloadedAt": "2024-12-06T05:37:57.137Z"
    }
]
```