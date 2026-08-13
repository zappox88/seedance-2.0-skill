# Seedance 2.0 asset-reference syntax by platform

Seedance's asset-reference tag is **platform-specific**. The same prompt text is not portable between the Dreamina UI and the BytePlus API. This is the single most common reason a prompt that works in the web UI behaves differently through the API.

## The mapping

| Platform | Image | Video | Audio |
|---|---|---|---|
| BytePlus API | `[Image 1]` | `[Video 1]` | `[Audio 1]` |
| Dreamina UI | `@Image 1` | `@Video 1` | `@Audio 1` |
| Volcengine (Chinese) | `@图片1` | `@视频1` | `@音频1` |
| Fal | `@Image1` | `@Video1` | `@Audio1` |
| MuAPI | `@image1` | `@video1` | `@audio1` |

Note the spacing differences: Dreamina and BytePlus use a space before the index, Fal and MuAPI do not.

## The tag is not the binding

This is the part that causes the most confusion.

The tag does **not** attach the asset. Attachment happens through the `role` field on each content part in the API request:

```jsonc
content: [
  { type: "text",      text: "…[Image 1] (the speaker) looks to camera…" },
  { type: "image_url", image_url: { url: "…" }, role: "reference_image" },
  { type: "audio_url", audio_url: { url: "…" }, role: "reference_audio" }
]
```

The `role` is authoritative. The tag is a *textual pointer* that tells the model which of the attached assets a given sentence is talking about. Consequences:

- Using the wrong dialect does not break the attachment. It weakens the pointer.
- Typing `[Image 3]` when only one image is attached does not create a third image.
- Index order follows the **order of appearance in the request**, starting at 1.

## Anti-ambiguity rule

Whichever dialect you use, always follow the reference with a noun:

```
Correct:    [Image 1] (Lee) stands up and walks towards [Image 3] (Sue)
Correct:    The girl in [Image 2] is on the left of the frame
Incorrect:  [Image 2] location is…
Incorrect:  [Image 1] runs towards…
```

Without the noun, the model can read the reference together with a following number or quantifier and generate the wrong count of subjects. Brackets self-delimit better than `@`, but the rule still applies.

## Audio behaviour

Attaching `reference_audio` does **not** put your audio in the output. Seedance generates audio natively, in the same pass as the picture; a supplied track acts as a structural reference (rhythm, tempo, cadence, register) and drives lip-sync timing, but the output voice is synthesised.

This holds for the standard, fast and mini tiers, and for Seedance 2.5. Prompt wording cannot override it — there is no mode that emits your file.

If you need a specific voice, plan for a post-processing step: render the video, mux your own audio, and use a dedicated lip-sync model to re-drive the mouth to your track.

## Verifying which surface you are on

Check the host your code posts to:

| Host | Dialect |
|---|---|
| `ark.<region>.bytepluses.com` | `[Image 1]` |
| Dreamina / CapCut web UI | `@Image 1` |
| `fal.run` / `fal.ai` | `@Image1` |
