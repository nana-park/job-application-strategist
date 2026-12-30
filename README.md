# Job Application Strategist

**Career Workspace** for organizing company research and job application materials.

## Content source and publishing

This repository is the presentation and publication site. The private **Application Writer Multi-Agent** workflow is the source of truth for the analysis instructions, JSON schemas, HTML renderers, and templates. This site is not a separate research workflow. The public `application-writing-agents` repository is not the source renderer for this site.

Authorized maintainers generate and validate reports in the private writer workspace, review the public content, then copy only approved HTML and required assets into this repository. Publication must go through the private writer pipeline gates — `init` → research workflow → `run` → `verify` → `prepare` → `verify-prepare` → `publish-plan` — and only the exact reviewed `publish-plan` diff may be promoted. Rendering a report by hand, editing generated HTML directly, or pushing report files without those gates is not an accepted publication path, even though GitHub Pages itself cannot enforce the gate. Company reports are published under `company-*/<date>/report-*/`; job pages and related analyses are under `company-*/jobs/`. Private JSON, source notes, execution records, archives, and unprotected applicant information must stay out of the public export.

There is no background pull or sync from the private source. Authorized maintainers can explicitly run the writer's `scripts/writer_pipeline.py prepare` command to validate and stage allowed HTML/assets against a read-only copy of this site. Its `verify-prepare` and `publish-plan` commands check and describe the proposed export; they do not push. Content review, approval, promotion and publication remain separate steps. GitHub Pages serves committed files and currently does not enforce that private local gate. See the private writer README and `docs/writer-pipeline.md` for maintainer instructions; private access is not needed to read this site.

**[Open the site →](https://nana-park.github.io/job-application-strategist/)**

![Career Workspace company list](docs/images/career-workspace.jpg)

## What it does

- Company Research
- JD Analysis
- Essay Question
- Application Strategy (지원전략)
- Employee Interviews (현직자 인터뷰)

## Public landing page rules

- The outermost landing page is English: company display names, research dates and card actions. Keep Korean names in `data-company-name` and English names in `data-company-name-en` so both remain searchable. Research report bodies keep their original language.
- Before publishing a new company, replace the generic `Career notes` visual with its official logo as a local file under `assets/landing/`. Never reference an external CDN from inside the logo file (an SVG pointing at a remote image URL broke on 2026-12-30); embed the image in the file or commit the image file itself. Record its official source and check date here. Match existing card sizing; do not redraw or distort the logo. The writer `prepare` export allowlist does not include logo images, so a new logo is committed in its own separately approved push.
- New-company presentation checklist: official local logo in `assets/landing/` with its source recorded below; English display name and card copy; Korean name in `data-company-name` and English name in `data-company-name-en`; research date matching the published report; company and report links resolving; both Korean and English search finding the card; logo visibly rendering in the browser (not just present in markup).
- Writer-generated new cards are provisional presentation. Review their logo and English copy before promotion; updates must preserve approved visuals and wording while refreshing the date.
- Verify the live landing page, both language searches, logo loading and the company/report link after deployment. A successful push alone is not completion.

Kakao logo: official CI PNG https://t1.kakaocdn.net/kakaocorp/kakaocorp/admin/mediakit/47e79e4a019300001.png via https://www.kakaocorp.com/page/detail/11340 (official corporate site, checked 2026-12-30), referenced unmodified from assets/landing/kakao.svg.

Coupang logo: https://www.aboutcoupang.com/wp-content/themes/aboutcp/assets/images/logo.svg (official corporate site, checked 2026-12-30).

Olive Young logo: https://corp.oliveyoung.com/img/common/logo/logo-493996034cacc186f5e6965f8d5b876f.svg (official corporate site, checked 2026-11-06).

## Structure and setup

Static HTML, CSS, and JavaScript, served on GitHub Pages without a build step.

- `index.html`: company list
- `company-*/`: company and job application materials
- `assets/fonts/`: bundled fonts
- `tools/`: document protection utilities and synthetic test pages

Serve the repository root with a static HTTP server for local use. GitHub Pages publishes the root (`/`) of `main` with `.nojekyll`; internal links and image paths are relative.

The screenshot shows the public home page without unlocked personal materials; `synthetic` and `demo` pages under `tools/` use synthetic data and public test keys.

NAVER logo: https://www.navercorp.com/img/common/logo.svg (official corporate site stylesheet, checked 2026-11-12).

Kakao Pay logo: https://opening-attachments.greetinghr.com/2024-01-29/e0bfa911-92d7-4d67-8add-ec3f680e6897/BI_recruit.png (official careers page logo, checked 2026-12-03).

### Brand artwork correction (2026-12-03)

- NAVER: official primary green Logotype_Green.svg, preserved unmodified from https://static-homepage.pstatic.net/cdn-static/naver/download/NaverBrand_Resource.zip ; guide: https://navercorp.com/company/brandGuide . Replaces the black header variant.
- Kakao Pay: official payment_icon_yellow_large.png, preserved unmodified from the logo download at https://partner.kakaopay.com/partner/online/guide/payment-method . Replaces the incorrect pay recruit artwork. Yellow background is part of the official asset.

KakaoBank logo: official Digital_Signature_Horizontal_Primary_Black.svg, unmodified from KakaoBank_BrandAsset_V2.0.zip at https://www.kakaobank.com/view/about/brand/resource (checked 2026-12-07). Card background uses official KakaoBank Yellow #FFE300.
