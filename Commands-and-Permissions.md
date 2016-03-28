## Private Messages
* **Description:** Handles private messages. If the message is a Youtube or Soundcloud URL, it will be added to the queue.
* **Default Permission:** Mute Members
* **DJ Mode:** All users have permission for this.

## Song Request
* **Syntax:** add [url]
* **Description:** Adds a Youtube or Soundcloud URL to the queue
* **Aliases:** add, song, music, set
* **Default Permission:** Mute Members
* **DJ Mode:**
  * All users have permission for this command.
  * If you are not in the Wait List, this command will add you into it.
  * If you are already in the Wait List, your song will be changed

## Skip
* **Syntax:** skip
* **Description:** Skips the current music
* **Aliases:** skip, skp, next
* **Default Permission:** Mute Members

## Youtube Video Request
* **Syntax:** youtube [url]
* **Description:** Adds a Youtube URL to the queue
* **Aliases:** youtube, yt, video
* **Default Permission:** Mute Members
* **DJ Mode:** All users have permission for this command.

## Soundcloud Track Request
* **Syntax:** soundcloud [url]
* **Description:** Adds a Soundcloud URL to the queue
* **Aliases:** soundcloud, sc
* **Default Permission:** Mute Members
* **DJ Mode:** All users have permission for this command.

## Shoutcast/Icecast Stream Request
* **Syntax:** icy [stream address]
* **Description:** Adds a radio stream to the queue
* **Aliases:** icy, shoutcast, icecast, stream
* **Default Permission:** Mute Members

## Audio File Request
* **Syntax:** file [file path]
* **Description:** Adds a file to the queue. Should work with most audio types
* **Aliases:** file, fs, mp3
* **Default Permission:** Mute Members

## Wait List Join
**Only available in DJ Mode**

* **Syntax:** join
* **Description:** Adds you to the Wait List
* **Aliases:** join, join-wl, join-waitlist
* **Default Permission:** Everyone

## Playlist Request
**Only available in Playlist Mode**

* **Syntax:** playlist [file path/directory path/youtube url/soundcloud url]
* **Description:** Adds a playlist to the queue. Only works with Youtube and Soundcloud if keys are set
* **Aliases:** playlist, pl
* **Default Permission:** Mute Members
.