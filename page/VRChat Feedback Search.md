I built this because I kept struggling to find reports with Canny's built-in search. I archive VRChat's public posts and their comments so I can search years of feedback in one place. [Open Feedback Search](https://vrchat-canny.hackebein.dev/)

<style>
.archive-themes {
  display: block;
  position: relative;
}
.archive-themes .archive-theme-light {
  position: absolute;
  inset: 0;
  clip-path: polygon(0 0, 64% 0, 40% 100%, 0 100%);
}
#feature-comparison ~ table {
  width: 100%;
  table-layout: fixed;
  font-size: 1rem;
  line-height: 1.4;
  overflow-wrap: anywhere;
}
#feature-comparison ~ table tr { background: transparent; }
#feature-comparison ~ table :is(th, td) {
  border: 0;
  border-block-end: 0.0625rem solid var(--site-line);
  padding: 0.65rem 0.5rem;
  vertical-align: top;
}
#feature-comparison ~ table :is(th, td):first-child { padding-inline-start: 0; }
@media (max-width: 36rem) {
  #feature-comparison ~ table { font-size: 0.875rem; }
  #feature-comparison ~ table :is(th, td) { padding-inline: 0.25rem; }
  #feature-comparison ~ table th:nth-child(2) { width: 18%; }
  #feature-comparison ~ table th:nth-child(3) { width: 30%; }
}
</style>

<figure class="signal wide-media">
  <a class="archive-themes" href="https://vrchat-canny.hackebein.dev/?q=camera&amp;board.name=Bug%20Reports">
    <img src="/VRChat%20Feedback%20Search/search-archive.png" width="1440" height="900" alt="Search results for camera in Bug Reports, shown in light and dark mode">
    <img class="archive-theme-light" src="/VRChat%20Feedback%20Search/search-archive-light.png" width="1440" height="900" alt="">
  </a>
  <figcaption>The same search in light and dark mode</figcaption>
</figure>

## Feature comparison

The site and the userscript use the same archive search. I can find a report from something someone said in the replies, filter by commenter and date, or use Lucene to write a more specific query. [Install the userscript](https://vrchat-canny.hackebein.dev/install.html)

| Feature | Canny | Canny + userscript | Archive site |
| --- | --- | --- | --- |
| Search and filter by status | Yes | Yes | Yes |
| Search archived posts and comments | — | Yes | Yes |
| Read full threads in results | — | — | Yes |
| Post, vote and reply | Yes | Yes | Via Canny |
| Overview | Yes | Feedback highlights | — |
| Analytics | — | — | Status trends and CSV |
