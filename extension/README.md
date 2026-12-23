# LotKeys Facebook Posting Buddy

Current beta **V0.1.26**

[Download Posting Buddy V0.1.26](./releases/LotKeys-Facebook-Assistant-Beta-v0.1.26.zip)

1. In Posting Buddy, click **Check for update**, then **Download V0.1.26**.
2. Extract the ZIP into the same unpacked extension folder, replacing its files. Keep a backup of the old folder.
3. Open `chrome://extensions` and reload Posting Buddy. Refresh the LotKeys and Facebook tabs.
4. Click **Check for update** again to confirm V0.1.26. Use **Sync** to refresh the listing previews.

The first six previews are a sample. The extension checks the full selection before replacing photos. A missing or changed selection stops the transfer. Verify the photos and order in the Facebook draft before publishing. The extension never presses Publish. To revert, restore the old folder or extract the [previous V0.1.25 package](./releases/LotKeys-Facebook-Assistant-Beta-v0.1.25.zip) there and reload.

## Earlier releases

**V0.1.25**

Update Photos now accepts Facebook's explicitly empty photo uploader, without requiring old-photo removal buttons. Existing-photo replacement prepares and decodes every new image before removing anything, checks removal controls within the upload section, and reacquires the live picker after Facebook rebuilds its grid. A selected video in a mixed picker is retained. Progress uses the actual photo count after Facebook clears FileList; a video alone cannot count as Photos filled.

[Download Posting Buddy V0.1.25](./releases/LotKeys-Facebook-Assistant-Beta-v0.1.25.zip). Extract it, replace the files in the **same unpacked extension folder**, press **Reload** for Posting Buddy at `chrome://extensions`, reload Facebook, then press Sync in Posting Buddy. Installing the website update alone does not replace Chrome's loaded extension files.

Saved Listing names, unchecked Details/Description, permissions and the review-before-save workflow remain. Posting Buddy never clicks Facebook's final Save/Update/Publish action. Live Facebook confirmation is still needed after installing this release.

[Previous .24 release](./releases/LotKeys-Facebook-Assistant-Beta-v0.1.24.zip) · [Older .23 release](./releases/LotKeys-Facebook-Assistant-Beta-v0.1.23.zip).
