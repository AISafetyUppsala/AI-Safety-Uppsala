Github for AI Safety Uppsala.

In this repository, we will make demos that will be used during the AI Safety Meetings.
We will also including references to articles and summarized versions with interesting questions.

## Adding an event

Edit `index.html` and add an `<li>` to `#upcoming-list` (or `#past-list`) with a
machine-readable start and end, e.g.

```html
<li data-end="2026-12-10T19:00:00+01:00"><time datetime="2026-12-10T17:30:00+01:00">Thursday, 10 December, 17:30–19:00</time> <a href="https://luma.com/...">Apply</a></li>
```

On page load the events are sorted by start time, and anything whose end time has
passed is moved into the collapsible "Past events" section automatically. The link
text is set from the state too ("Apply" while upcoming, "Details" once past), so
the text written in the markup only acts as the no-JS fallback.
