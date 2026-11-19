# Local browser storage

The complete website is in `index.html`, including its styles, behavior, and code-managed content section. It has no Firebase or other backend. The teacher creates one username and password the first time, then teacher-uploaded materials, questions, and attachments are saved in that browser's IndexedDB.

## Add shared-with-this-copy content in code

Open `index.html` and find the `site-content` block near the bottom. Add items to its `resources` or `questions` arrays. This content is loaded whenever the page opens, so it remains available after browser storage is cleared. It is included with this copy of the site; it does not sync changes to other copies or devices.

Put files beside `index.html` (or in a subfolder such as `files`) and use a relative path. For example, `"file": "files/unit-1.pdf"` or `"image": "files/atom-model.png"`. Public `https://` links also work. Code-managed items are read-only in the teacher interface; edit or remove them in `index.html`.

Resource format:

```json
{
  "id": "unit-1-slides",
  "title": "Atomic Structure Slides",
  "file": "files/unit-1.pdf",
  "file_name": "unit-1.pdf"
}
```

Question format:

```json
{
  "id": "atomic-number",
  "topic": "Atomic structure",
  "prompt": "What does the atomic number identify?",
  "choice_a": "The number of protons",
  "choice_b": "The number of neutrons",
  "choice_c": "The total number of particles in the nucleus",
  "choice_d": "The number of energy levels",
  "correct_option": "A",
  "explanation": "The atomic number equals the number of protons in an atom.",
  "image": "files/atom-model.png",
  "explanation_video_url": "https://example.com/lesson"
}
```

Use a unique `id` for each item. Optional question fields `image` and `explanation_video_url` can be omitted. Remove either field from the example if you do not need it. JSON requires double quotes and does not allow comments or a comma after the last item.

- Use the same Chrome profile and published site address to keep seeing the saved content.
- Students using another device or browser will not see the teacher's local changes.
- Data saved from a `file://` preview does not move to the published website.
- Clearing the browser's site data can erase saved materials and the teacher login.
- The password is stored as a salted hash, but this is only a basic local lock. It does not securely protect content from someone with access to the browser or developer tools.

Students can review and answer questions in the same browser without signing in. Use this mode for a personal or single-device site; sharing content across devices requires a hosted backend.
