# Connect Document Visual Reference

## Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Blue | `#0078D4` | Primary — section headers, engagement tags, links |
| Dark Blue | `#005A9E` | Account header gradients |
| Navy | `#002050` | Cover page, metric badges, h1 text |
| Light Blue | `#E5F1FB` | Engagement impact block backgrounds |
| Green | `#107C10` | Revenue impact blocks |
| Light Green | `#DFF6DD` | Revenue block backgrounds |
| Gold | `#F7A600` | Quote borders, compete win highlights |
| Light Gold | `#FFF4CE` | Quote backgrounds, compete win backgrounds |
| Purple | `#8661C5` | Technical depth blocks |
| Light Purple | `#F0E6FF` | Technical block backgrounds |
| Orange | `#D83B01` | Compete Win tag background |

## Page Setup

```css
@page {
  size: letter;
  margin: 0.6in 0.65in 0.8in 0.65in;
}
```

## Cover Page Pattern

The cover uses a gradient background with white text and stat cards:

```css
.hero {
  background: linear-gradient(135deg, #0078D4 0%, #005A9E 50%, #002050 100%);
  color: white;
  width: 8.5in;
  height: 11in;
}
```

Stat cards show 4-5 key metrics: accounts managed, revenue influenced, compete wins, etc.

## Impact Block Pattern

```html
<div class="imp green">
  <span class="tag rev">REVENUE IMPACT</span>
  <div class="imp-title">Title of the Impact</div>
  <div class="imp-body">
    Description with <strong>bold key phrases</strong>,
    <span class="metric">$X ACR</span> numbers,
    and <span class="behavior">Customer Obsession</span> tags.
  </div>
</div>
```

## Quote Pattern

```html
<div class="quote">
  "The actual quote text from the stakeholder."
  <span class="attr">— Name, Title, Date
    <span class="ref">(See Appendix A)</span>
  </span>
</div>
```

## Appendix Pattern

Each appendix entry:
```html
<h3>Appendix A: Person Name — Evidence Type</h3>
<div class="appendix-img">
  <img src="{base64_image}" alt="description">
  <p class="caption">Brief description of what this screenshot shows</p>
</div>
```
