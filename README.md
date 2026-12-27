# Review a TikTok video before publishing

<!-- adc-guide-date=2026-12-27 -->

You have a finished vertical coffee demo and two TikTok accounts. Before uploading anything, check that the right cut, caption, account, and visibility are all on the same review sheet. This tutorial adapts [Ace Data Cloud’s creation-to-TikTok walkthrough](https://platform.acedata.cloud/blog/ace-data-cloud-ai-video-to-tiktok?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tiktok_video_review_readme_source_blog) and includes a local preflight you can run without API credentials.

## What you need

- A vertical video you have permission to publish, including the soundtrack. Bring your own clip or prepare one in [Seedance in Studio](https://studio.acedata.cloud/seedance?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tiktok_video_review_readme_product).
- A [Studio workspace](https://studio.acedata.cloud/?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tiktok_video_review_readme_studio) and access to the TikTok account you intend to use. Connector availability and publishing options depend on your account.
- Python 3 for the optional local example. No live API calls are needed for that example.

## 1. Select the exact video and account

Play the final cut through once and note its revision and duration. In [Studio connector settings](https://studio.acedata.cloud/console/connectors?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tiktok_video_review_readme_studio), look for TikTok. If it is available, follow the authorization flow and compare the connected account name with the intended destination. If you cannot confirm the account, stop before any upload.

## 2. Ask for a preview, not an upload

Select the final clip in Studio and use a prompt like this:

> Prepare a review sheet for `coffee-demo-v3.mp4`, intended for `@coffee_demo`. Suggest two short English captions. Show the connected account, available visibility choices, and whether comments, Duet, and Stitch can be enabled. Mark anything you cannot verify as unknown. Preview only: do not upload, create a draft, or publish.

The expected result is a review sheet, not a TikTok post or a draft receipt. Choose a caption, compare the account and settings with the connector, and review the music and visuals yourself. If a setting is unknown, verify it rather than guessing.

## 3. Dry-run a developer preflight

TikTok’s creator-info response documents `privacy_level_options`, `max_video_post_duration_sec`, and the interaction flags `comment_disabled`, `duet_disabled`, and `stitch_disabled`. This example uses made-up values for those documented fields. Replace them with a fresh, authorized creator-info response only when integrating your own client. Studio users can check the corresponding options in the connector instead.

```python
creator = {
    "privacy_level_options": ["SELF_ONLY"],
    "max_video_post_duration_sec": 60,
    "comment_disabled": False,
    "duet_disabled": True,
    "stitch_disabled": True,
}
connected_account = "@coffee_demo"  # Example value from the connector
review = {
    "account": "@coffee_demo",
    "duration_sec": 15,
    "privacy": "SELF_ONLY",
    "enable_comments": False,
    "enable_duet": False,
    "enable_stitch": False,
}

problems = []
if review["account"] != connected_account:
    problems.append("Wrong destination account")
if review["privacy"] not in creator["privacy_level_options"]:
    problems.append("Visibility is not available")
if not 0 < review["duration_sec"] <= creator["max_video_post_duration_sec"]:
    problems.append("Video duration is outside the account limit")
for feature, flag in [("comments", "comment_disabled"),
                      ("duet", "duet_disabled"), ("stitch", "stitch_disabled")]:
    if review[f"enable_{feature}"] and creator[flag] is not False:
        problems.append(f"Cannot enable {feature}")

print("BLOCKED: " + "; ".join(problems) if problems
      else "READY FOR HUMAN REVIEW — nothing uploaded or posted")
```

Save it as `preflight.py` and run `python3 preflight.py`. The sample prints `READY FOR HUMAN REVIEW — nothing uploaded or posted`. Change the clip duration to `61` or enable Duet to exercise a blocked case. `SELF_ONLY` is a private fixture, not a recommendation to preselect visibility in a live publishing UI. Let the reviewer choose from the current account options.

## 4. Submit only after approval, then verify the outcome

If the connector only offers draft uploads, use that route after approval and finish the post from the TikTok inbox notification. If direct posting is offered, confirm the exact clip, account, caption, and visibility before submitting. A successful upload or a processing receipt is not proof of a public post. Check the final status and, if public visibility was intended, open the resulting link signed out.

| Symptom | What to do |
| --- | --- |
| TikTok is missing or authorization cannot be confirmed | Check connector availability and reconnect the intended account. Do not submit to another account as a workaround. |
| Visibility is absent, the clip is too long, or an interaction is unavailable | Refresh creator options. Choose a supported setting or trim the clip and review the new cut. |
| Upload succeeded but no post is visible | Check whether you used the draft route, whether processing is still underway, or whether the post is private. Unaudited direct-post clients are restricted to private visibility. |

## Sources

- [Ace Data Cloud: From Idea to TikTok](https://platform.acedata.cloud/blog/ace-data-cloud-ai-video-to-tiktok?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=tiktok_video_review_readme_source_blog)
- TikTok for Developers: [Query Creator Info](https://developers.tiktok.com/docs/en/content-posting-api-reference-query-creator-info), [Direct Post](https://developers.tiktok.com/docs/en/content-posting-api-reference-direct-post), and [Upload Video](https://developers.tiktok.com/docs/en/content-posting-api-reference-upload-video).
