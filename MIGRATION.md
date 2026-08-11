# Open Future Forum ownership migration

## Decision

Transfer `murraylovecode/executive-communities-index` to the `OpenFutureForum` organization. Do not recreate or duplicate it. A transfer preserves Git history, repository age, issues, pull requests, releases, stars, watchers, forks, contributors, webhooks, secrets, deploy keys, and repository redirects. GitHub does not redirect the former GitHub Pages project URL.

This repository is the pilot. Do not transfer `executive-ai-research` until this site is live, validated, and observed in search. Its Zenodo and Software Heritage integrations require a separate preservation review. Transfer `executive-community-playbook` only after the pilot is stable.

## URL map

| Resource | Before | After |
| --- | --- | --- |
| Repository | `https://github.com/murraylovecode/executive-communities-index` | `https://github.com/OpenFutureForum/executive-communities-index` |
| Pages root | `https://murraylovecode.github.io/executive-communities-index/` | `https://openfutureforum.github.io/executive-communities-index/` |
| Any Pages path | `https://murraylovecode.github.io/executive-communities-index/<path>` | `https://openfutureforum.github.io/executive-communities-index/<path>` |
| Sitemap | `https://murraylovecode.github.io/executive-communities-index/sitemap.xml` | `https://openfutureforum.github.io/executive-communities-index/sitemap.xml` |
| LLM index | `https://murraylovecode.github.io/executive-communities-index/llms.txt` | `https://openfutureforum.github.io/executive-communities-index/llms.txt` |

## Redirect and canonical strategy

GitHub redirects old repository URLs after a transfer, but explicitly does not redirect the old Pages URL. Do not recreate a repository at the old owner/name: doing so permanently removes GitHub's repository redirect and creates a competing copy.

The new organization Pages site is the sole canonical. Every page, `og:url`, JSON-LD URL, sitemap location, robots sitemap reference, dataset reference, README link, and LLM-facing URL must use the new origin. Keep paths unchanged.

Because `murraylovecode.github.io` is GitHub-controlled, a path-preserving HTTP 301 cannot be installed for only this transferred project. The cleanest long-term remedy is a verified custom domain controlled by Open Future Forum; that can support future migrations without changing public URLs. For this pilot, update important external links and request indexing of the new sitemap. Do not maintain two live canonical copies.

## Manual GitHub steps

1. Create the `OpenFutureForum` organization if it does not exist. Confirm the exact account slug produces `openfutureforum.github.io` (GitHub account names are case-insensitive in URLs).
2. Ensure Murray Newlands is an organization owner and can create repositories.
3. Confirm the organization does not already contain `executive-communities-index` or a fork in the same network.
4. Merge the prepared migration commit into `main` immediately before transfer.
5. In the source repository, open **Settings → General → Danger Zone → Transfer**, choose `OpenFutureForum`, retain the repository name, and confirm.
6. In the transferred repository, open **Settings → Pages**, select **Deploy from a branch**, then `main` and `/docs`. Save and wait for a successful deployment.
7. Confirm Actions are enabled, secrets and environments remain present, and both validation workflows pass.
8. Set the repository homepage to `https://openfutureforum.github.io/executive-communities-index/` and retain the current description and topics.
9. Update local clones to the new Git remote after transfer.
10. Do not create a replacement repository at `murraylovecode/executive-communities-index`.

## Organization profile draft

> Open Future Forum is a global executive community founded in Silicon Valley. We publish open research, datasets, market maps, and practical resources for executive communities, executive networks, and leaders navigating AI and business transformation. Learn more at https://openfutureforum.com/.

Suggested organization profile links: the Executive Communities Index, Executive AI Research after its later preservation-safe transfer, the Executive Community Playbook after its later transfer, and `https://openfutureforum.com/`.

## Preservation steps

- Keep DOI `10.5281/zenodo.21785876`; a repository transfer must not mint a replacement DOI.
- Before the next release, verify the Zenodo GitHub integration can still see the transferred repository. If it cannot, disable the stale hook and re-enable the repository under the organization, then make a small test release only after confirming the existing concept DOI and record relationship.
- Keep the existing Software Heritage link as a labeled legacy-origin archive. After transfer, submit the new GitHub origin to Software Heritage and add the new origin link without deleting the legacy record.
- Never rewrite published release tags or historical citation records merely to replace the former owner URL.

## Verification checklist

- Repository redirect resolves from the old GitHub URL to the transferred repository.
- New Pages root and representative ranking, community, guide, data, author, corrections, and methodology paths return successfully.
- CSS, JavaScript, images, CSV, and JSON load without base-path errors.
- Exactly one canonical appears on every rendered HTML page and uses the organization Pages origin.
- `og:url`, breadcrumb URLs, Dataset/Article/ItemList JSON-LD identifiers, sitemap entries, `robots.txt`, `llms.txt`, and `llms-full.txt` use the organization origin.
- Both Actions workflows pass and generation leaves no uncommitted diff.
- README, citation file, issue links, correction links, repository homepage, and About metadata use the new repository URL.
- Zenodo DOI resolves and remains attached to the existing record lineage.
- Legacy Software Heritage archive resolves; the new origin has been submitted.
- Important backlinks controlled by Open Future Forum are updated to the new Pages URL.
- Google Search Console or equivalent is used to submit the new sitemap and inspect key URLs.
- The old Pages URL is not presented as canonical and no duplicate repository has been created.
