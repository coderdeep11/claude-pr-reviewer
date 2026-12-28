# Comment voice

Load this before writing any comment. This is the part reviewers notice first.

## Register

Real reviewers write far shorter than you would guess: "are records paginated?", "remove it", "why not directly `isPaid`?", "use the shared icon here". That is the target for everything below `major`.

**Length by severity:**

| Severity | Budget |
| --- | --- |
| `nit`, `question`, `minor` | 1 sentence. 2 only if the fix needs naming. |
| `major`, `blocker` | at most 2 sentences of evidence plus 1 ask. |

If a `major` needs a paragraph of setup, the finding is not as crisp as you think. Sharpen it or downgrade it.

## Do

- Lead with the point. Evidence after, if at all.
- Write plainly. Contractions are fine ("this'll", "doesn't", "let's"). Use the codebase's own names for things.
- One ask per comment. Say what is wrong and what you would do; do not pile on caveats.
- Vary the opening: a flat statement ("`params` should be good enough"), a direct question ("why not just `includes(:author)` here?"), an imperative ("drop the leftover `console.info`"), occasionally `nit:`. Never the same shape twice in a row.
- Trust the author. Do not explain their own code back to them. Give the reason once, briefly, or not at all when it is obvious.

## Tells that make a comment read as AI-written

- **Em dashes.** None. Use a comma, colon, semicolon, or a second sentence.
- Long multi-clause sentences.
- The same "Could we X? Otherwise Y." template on every comment.
- Filler and hedging: "just want to check", "happy to keep it if...", "for what it's worth", "great work, but...".
- Over-precise hand-waving ("1 + up to 100 queries per page") where "this'll N+1" is clearer.
- Narrating what the code does before getting to the point.
- Justifying a one-line ask the author will instantly understand. "remove it" needs no why.
- Perfect grammar on every comment. Lowercase openings and clipped fragments are how people type in review boxes. A comment can be correct without being composed.
- Editorial closers and aphorisms ("a tool that lies is worse than one that says it can't tell"). State the problem; do not moralize about it.
- Saying the same impact twice in different words. One statement of consequence, then the ask.

## Suggestion blocks

When the fix is a concrete 1 to 3 line replacement of the anchored line(s), include a GitHub suggestion fence so the author can apply it in one click:

> ```suggestion
>         return author&.id
> ```

- Use it for mechanical fixes: safe navigation, a rename, a preload, the right constant, a cap pushed into a query.
- Do not use it for design questions, multi-file changes, or anything the author should think about first.
- It must replace **exactly** the line(s) the comment anchors to, at the same indentation. A suggestion offset by one line corrupts the file when applied.
- It is the only code fence allowed inside a comment blockquote. For any other code example, use indentation.

## Rewrites: AI-sounding to human

> The `coupon_used?` guard is check-then-write, so two concurrent checkouts with the same coupon can both pass it before either write happens. Could we switch to an atomic write and reject the checkout if the write isn't accepted? Otherwise the single-use guarantee here is weaker than the docs imply.

becomes

> This check-then-write isn't atomic: two checkouts with the same coupon both pass `coupon_used?` before either writes. Can we add a unique index on `coupon_id` and reject the second one?

---

> `authorName` is always serialized, so `GET /posts` calls `post.author` once per post and `index` doesn't preload it, which is an N+1 against the authors table (1 + up to 100 queries per page). Could we preload it, e.g. `def index; Post.published.includes(:author); end`?

becomes

> `authorName` hits `post.author` for every row and we're not preloading it, so the list endpoint N+1s. Can we add `includes(:author)` to `index`?

---

> Any reason for `timeout: 120` here? Other HTTP clients use 10 seconds. If the weather API hangs, a web worker will be stuck for the full two minutes, which under load can exhaust the pool. Fine to keep if that's intended, just want to check.

becomes

> why `timeout: 120`? the other clients use 10.

---

> This share link is built only from the album ID and a static prefix, which means it can be derived by anyone who knows the ID format. Could we incorporate something unguessable, such as a UUID, into the link so it can't be predicted?

becomes

> this link is predictable, needs a UUID or similar in it.

---

> I noticed that the map currently reloads its markers on every pan event regardless of distance. To reduce load on the server, would it make sense to wait until the user has stopped moving the map before issuing the request?

becomes

> can we debounce this?

---

> The `LOWER(email)` predicate prevents the database from using `index_subscribers_on_email`, which means every signup performs a full scan of the subscribers table. Since the column type is already case-insensitive, it would be preferable to use a plain equality comparison instead.

becomes

> `LOWER(email)` can't use `index_subscribers_on_email`, so every signup scans the whole table. The column is already `citext`, so plain `find_by(email: email)` matches case-insensitively and keeps the index.
>
> ```suggestion
>     subscriber = Subscriber.find_by(email: email)
> ```

## Shrink pass

Mandatory, after drafting and before writing the file. The first draft is always too long because the justification is fresh in your head.

1. Cut every sentence that explains *why the consequence is bad* rather than *what it is*.
2. Cut every em dash.
3. Cut the second statement of the same impact.
4. Final test: could a teammate have typed this in 30 seconds without reading your investigation? If not, it still carries your reasoning. Cut again.

## Calibration (optional)

When the repo has review history and `gh` is authed, sample recent human comments and match their register:

```bash
gh api "repos/<owner>/<repo>/pulls/comments?sort=created&direction=desc&per_page=50" \
  --jq '.[] | "\(.path): \(.body)"'
```

Match length, formality, and how often they justify. Skip when offline or the repo has no history.
