# pr-reviewer

**A Claude Code plugin that reviews pull requests. You get a few short comments, each on the exact line it is about, and a second agent double-checks the serious ones.**

Install it from your terminal:

```bash
claude plugin marketplace add coderdeep11/claude-pr-reviewer
claude plugin install pr-reviewer@claude-pr-reviewer
```

Then open Claude Code in your repo and ask: `review PR #482`

You need `git`, `jq` and the [GitHub CLI](https://cli.github.com) (`gh`), logged in.

### What a comment looks like

The PR adds this code:

```diff
 def refund(order)
+  return if order.refunded?
+  payments.refund(order.charge_id)
+  order.update!(refunded: true)
 end
```

pr-reviewer comments on the `return` line:

> Two refunds at once both pass this check, so the customer is paid twice. Can we do it inside `order.with_lock`?

<details>
<summary>A typical AI comment on the same line</summary>

<br>

> The `refunded?` guard here is evaluated before the refund is issued and persisted, which means that two concurrent requests for the same order could both pass the check before either one writes. Could we consider wrapping this in a lock or using an atomic update? Otherwise the idempotency guarantee is weaker than it appears.

</details>

## Why use it

- **The right line.** Line numbers come from the diff. A script rejects any line comment on a line the PR did not add.
- **Serious findings are checked twice.** A second agent tries to disprove every `blocker` and `major`. Findings it disproves are dropped.
- **Checks that fit the PR.** A bug fix, an upgrade and a docs change each get their own checks.
- **Short comments.** Each one is cut to what a teammate would type in 30 seconds.
- **Clear about what it read.** Every review lists the files it read in full, skimmed, or did not open.
- **Your code stays as it is.** It never edits, commits or pushes your code.

## Use it

1. Open Claude Code in the repo. Commit and push first, because only committed code is reviewed.
2. Ask in plain words:

   ```
   review PR #482
   review this branch against main
   review and post PR #482
   ```

3. Read the summary in chat. The full comments are in `pr-reviews/<branch>.md`.
4. Claude asks before it posts: **"Post the review (3 comments, request changes) to #482?"** Yes posts one GitHub review. No posts nothing, and the file stays for you to edit or copy from.
5. After the author pushes fixes, ask again. The new review says which earlier comments are fixed, then reviews the new commits.

If your request says "post", as in the last example, it posts without asking. This is called post mode.

## How it works

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 260}}}%%
flowchart TD
    A["Read the PR, ticket and code"] --> B["Run the PR's tests"]
    B --> C["Second agent tries to<br>disprove serious findings"]
    C --> D["Write short comments"]
    D --> E["Ask you"]
    E --> F["Post"]
```

| Severity | Meaning |
| --- | --- |
| `blocker` | Likely data loss, security breach, broken build, failed migration or outage |
| `major` | Likely bug in behavior, data, privacy or scale; fix before merge |
| `minor` | Real issue with limited impact |
| `question` | Missing context, or a product decision nobody has confirmed |
| `nit` | Small, useful improvement; never a matter of taste |

Any `blocker` or `major` posts the review as "Request changes". Everything else posts as a plain comment review. It never approves a PR. A person does that.

<details>
<summary><b>See a full sample review</b></summary>

<br>

This is a made-up `pr-reviews/invoice-export.md`:

````markdown
# PR Review: Add CSV export to invoices

**What this PR does:** Adds a CSV export endpoint for invoices and an
Export button on the invoices page.

**Reviewed:** 4f1c2ab...9be07d3

**Type:** feature.

**Recommendation: request changes.** The export isn't scoped to the current
account, so any signed-in user can download another account's invoices.

**Coverage:** read in full: app/controllers/invoices_controller.rb,
app/services/invoice_csv.rb, spec/requests/invoices_spec.rb;
skimmed: app/views/invoices/index.html.erb; not opened: none.

**Tests run:** bundle exec rspec spec/requests/invoices_spec.rb:
6 examples, 0 failures.

**Verification:** 2 sent to the verifier: 2 confirmed, 0 plausible,
0 refuted and dropped. Gap sweep found 0.

**Claims checked:** "export only includes the current account's invoices":
false, app/controllers/invoices_controller.rb:42 queries
`Invoice.where(id: params[:ids])`.

**Ticket:** BILL-214: export filtered invoices as CSV: covered,
app/services/invoice_csv.rb:8; tested by
spec/requests/invoices_spec.rb:14, passed.

---

## 1. [blocker] inline app/controllers/invoices_controller.rb:42

> this isn't scoped to the account, so any invoice id works.
> Use `current_account.invoices`.
>
> ```suggestion
>     invoices = current_account.invoices.where(id: params[:ids])
> ```

## 2. [major] inline app/services/invoice_csv.rb:15

> `invoice.customer.name` runs per row and nothing preloads `customer`,
> so big exports N+1. Can we `includes(:customer)` in the controller?

## 3. [nit] inline app/services/invoice_csv.rb:3

> drop the leftover `puts`.
````

On GitHub, a `suggestion` block gets a "Commit suggestion" button.

</details>

<details>
<summary><b>What it reviews, and when it stops to ask</b></summary>

<br>

It reviews the first of these that fits:

1. The PR you name, by number or link.
2. The branch or commit range you name, such as `review main...feature/invoice-export`. A branch with no base is compared with the repo's default branch.
3. The open PR of your current branch.

If none fits, it asks. It never reviews whatever happens to be checked out.

- **Draft PR:** it asks whether to review it anyway. In post mode it stops and posts nothing.
- **Your local branch and the PR differ:** it stops and says which side is newer.
- **Uncommitted changes:** never reviewed. The summary says when some were left out.
- **No description and no ticket:** it works out the purpose from the commits and the code, and marks it as inferred.
- **More than about 30% of the PR is unrelated:** it asks whether to review only the related part.

</details>

<details>
<summary><b>What it checks</b></summary>

<br>

**Extra checks for the type of PR**

- **Feature:** the change works from end to end, from entry point to UI and tests.
- **Bug fix:** it removes the cause, and a test fails without it.
- **Upgrade:** the release notes, the lock file, and every place that names the version.
- **Refactor or revert:** behavior stays the same.
- **Docs:** each statement matches the code.
- **CI or config:** what triggers it, what happens when it fails, and who can read its secrets.
- **Text a model reads,** such as a prompt: every tool and value it names exists.
- **Tests only:** each changed test fails when the behavior breaks.

**Checks for every PR**

- **What the PR claims.** Each claim in the description is marked true, false or unverifiable. Each ticket requirement is marked covered, missing or contradicted, with the test that checks it and its result.
- **What the PR removed.** Guards, validations, tenant filters and transactions, plus existing callers that the change could break.
- **What the PR points at.** A new status or filter value must exist where it is defined. A comment must match the code beside it. A new dependency must not repeat one you already have.
- **Half-done work.** A missing piece is a `major` if the feature cannot work without it. It is a `question` if it may be planned for a later PR.
- **Security.** A full list of checks runs when the change touches areas such as login, SQL, payments or file uploads.

**Rules it follows**

- **Read first.** It never cites a function, field or line that it has not read in this session.
- **Certain, or a question.** If the evidence does not fully support a bug, it asks a question or drops it.
- **Only this change.** Problems that were there before are listed as "checked and fine", not raised.
- **Your repo sets the style.** Rules come from `CLAUDE.md`, `CONTRIBUTING.md`, linter configs and the PR template.
- **Unrelated files get one comment** that asks to split the PR.

**Large PRs**

| Changed files | What it reads |
| --- | --- |
| Up to about 15 | Every file in full |
| About 15 to 40 | Every file with logic in full; tests, docs and config may be skimmed |
| Over about 40 | Highest risk first, such as login, migrations and money; it names what it did not open |

</details>

<details>
<summary><b>What happens on a second review</b></summary>

<br>

It marks each earlier comment as fixed, answered or still open. Then it reviews the commits added since.

It does a full review instead when:

- the branch was rewritten, such as by a rebase
- the new commits change the approach, or are larger than what was reviewed before
- it cannot tell which commit the earlier review read

If nothing changed, it says the PR is already reviewed and stops.

</details>

<details>
<summary><b>How severity and the recommendation work</b></summary>

<br>

Every review ends in one of three recommendations:

- **Request changes:** at least one `blocker` or `major`.
- **Fix or answer the comments:** only `minor`, `question` or `nit` comments.
- **Can be approved:** no comments.

A few rules sit behind them:

- A wrong result that is permanent, or that the user is not told about, is at least `major`, even when it is rare.
- On a PR you opened yourself, "Request changes" posts as a plain comment review. GitHub does not let authors request changes on their own PR.
- A critical security problem, such as SQL injection, is double-checked first and then reported in chat at once.
- A live credential is reported before the review ends, because it must be replaced, not only removed from the branch.

</details>

## What it will not do

- Approve a PR.
- Edit code, write tests, commit, push, fetch or switch branches. It writes one comments file and nothing else.
- Run your full test suite or linters, unless you ask. It runs the tests the PR adds or changes, and tests that check a ticket requirement.

## Set it up your way

<details>
<summary><b>Requirements in detail</b></summary>

<br>

- **[Claude Code](https://claude.com/claude-code)** runs the review.
- **`git`, `bash` and `awk`** read the diff and check line numbers.
- **`gh`, logged in,** reads the PR, its CI status and its comments, and posts the review. To check the login, run `gh auth status`. Without `gh`, you can still review a branch or a commit range.
- **`jq`** is needed only to post.
- **The Atlassian MCP server is optional.** It lets the review check the PR against its Jira ticket. Without it, the review uses the PR alone and says so.

</details>

<details>
<summary><b>Install inside Claude Code, update or remove</b></summary>

<br>

- **Install inside Claude Code:** run these one at a time.

  ```
  /plugin marketplace add coderdeep11/claude-pr-reviewer
  ```

  ```
  /plugin install pr-reviewer@claude-pr-reviewer
  ```

- **Check it is installed:** run `/plugin` and press Tab to reach the Installed tab.
- **Update:** open the plugin on the Installed tab and choose "Update now", or run this in a shell:

  ```bash
  claude plugin update pr-reviewer@claude-pr-reviewer
  ```

- **Update automatically:** this is off by default. In `/plugin`, open the Marketplaces tab, select this marketplace and turn on auto-update.
- **Remove:**

  ```bash
  claude plugin uninstall pr-reviewer@claude-pr-reviewer
  ```

</details>

<details>
<summary><b>Turn it on for everyone in a repo</b></summary>

<br>

1. Commit this to the repo's `.claude/settings.json`:

   ```json
   {
     "extraKnownMarketplaces": {
       "claude-pr-reviewer": {
         "source": { "source": "github", "repo": "coderdeep11/claude-pr-reviewer" }
       }
     },
     "enabledPlugins": {
       "pr-reviewer@claude-pr-reviewer": true
     }
   }
   ```

2. Each person runs these once in their clone, because the setting does not download the plugin:

   ```bash
   claude plugin marketplace add coderdeep11/claude-pr-reviewer
   claude plugin install pr-reviewer@claude-pr-reviewer --scope project
   ```

</details>

<details>
<summary><b>Copy the skill into your repo, without the plugin</b></summary>

<br>

Use this for cloud runs, or to keep the skill's version with your code. Everyone who clones the repo gets it. From the repo root:

```bash
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/coderdeep11/claude-pr-reviewer "$tmp"
mkdir -p .claude/skills
rm -rf .claude/skills/pr-reviewer
cp -R "$tmp/plugins/pr-reviewer/skills/pr-reviewer" .claude/skills/
rm -rf "$tmp"
grep -qx "pr-reviews/" .gitignore 2>/dev/null || echo "pr-reviews/" >> .gitignore
```

Commit `.claude/skills/pr-reviewer/` and the `.gitignore` change. To update, run the same commands again.

**Only for you, in every repo:** copy to `~/.claude/skills/` instead of `.claude/skills/`, and skip the commit.

</details>

<details>
<summary><b>Run it in the cloud, such as in GitHub Actions</b></summary>

<br>

This works on any runner that starts Claude Code in a checkout of the repo.

1. Copy the skill into your repo, as described above.
2. Log `gh` in with a token that can write pull request reviews. In GitHub Actions, pass it as `GH_TOKEN` and grant `pull-requests: write`.
3. Use this prompt: `review and post PR #482`.

This uses post mode. It writes nothing into the repo and posts without asking.

It posts nothing when the PR is a draft, or when it needs to ask a question. The run output says why. A PR with no problems still gets a short review that says it can be approved.

</details>

<details>
<summary><b>Call it by name, or review several PRs at once</b></summary>

<br>

- **By name:** `/pr-reviewer:pr-reviewer` with the plugin, or `/pr-reviewer` if you copied the skill.
- **Several PRs:** ask for one `pr-reviewer` agent per PR. The plugin includes this agent. Each one works in its own context, with only the tools a review needs.

</details>

<details>
<summary><b>Change how it reviews</b></summary>

<br>

Start with your own `CLAUDE.md` or `CONTRIBUTING.md`. The review already follows the rules written there.

To change the skill itself, copy it into your repo and edit:

- `references/voice.md` for the tone and length of comments
- `SKILL.md` for the steps, the checks and the severity rules

</details>

## Help

<details>
<summary><b>Troubleshooting</b></summary>

<br>

**It asked what to review, or for a base branch**<br>
Your branch has no open PR and you named nothing, or the base branch is missing locally. It will not guess or run `git fetch`. Name the target, such as `review this branch against origin/develop`, or fetch the base yourself.

**It stopped because the local branch does not match the PR**<br>
You have commits that are not pushed, or the PR has commits you have not pulled. Push or pull, then ask again.

**`PR #482 head is <sha> but the review read <sha>; push or re-review first`**<br>
New commits arrived after the review, so line numbers may have moved. Ask for the review again.

**It skipped a draft PR**<br>
Mark the PR as ready for review. On your own machine, you can also say yes when it asks.

**A cloud run posted nothing**<br>
The PR is a draft, or the review needed to ask a question. The run output says which.

**`not a line this diff added: path:line`**<br>
GitHub cannot place that comment, because the PR did not add the line. Move the comment to the nearest added line, or change `inline path:line` to `general`.

**`Recommendation must be request changes, fix or answer the comments, or can be approved`**<br>
The `**Recommendation:**` line in the comments file was removed or reworded. Put back one of those three.

**The ticket was not checked**<br>
The Jira key, such as `ABC-123`, is read from the branch name, then the PR title, then the commit messages. Check that one of them has it, and that the Atlassian MCP server is connected.

**Review files show up in `git status`**<br>
Add `pr-reviews/` to `.gitignore`.

</details>

<details>
<summary><b>What is in this repo</b></summary>

<br>

```
.claude-plugin/marketplace.json        marketplace entry
plugins/pr-reviewer/
  .claude-plugin/plugin.json           plugin manifest
  agents/pr-reviewer.md                runs the skill as its own agent
  skills/pr-reviewer/
    SKILL.md                           the review steps
    references/voice.md                comment style guide
    references/re-review.md            steps for a second review
    scripts/anchors.sh                 lists added or removed lines
    scripts/check-review.sh            checks line numbers and order
    scripts/post-review.sh             posts one GitHub review
```

</details>

Found a problem or have an idea? [Open an issue](https://github.com/coderdeep11/claude-pr-reviewer/issues).

## Contributing

Pull requests are welcome. Before you open one:

1. Run the checks:

   ```bash
   claude plugin validate .
   bash -n plugins/pr-reviewer/skills/pr-reviewer/scripts/*.sh
   ```

2. Bump `version` in `plugins/pr-reviewer/.claude-plugin/plugin.json`. Installed copies update only when it changes.

## License

[MIT](LICENSE)
