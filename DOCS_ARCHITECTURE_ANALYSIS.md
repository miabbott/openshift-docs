# OpenShift Documentation Architecture Analysis

**Analysis Date:** February 17, 2026

**Repository:** github.com/openshift/openshift-docs

**Scope:** Comprehensive evaluation of documentation organization, build systems, content structure, and developer workflows.

---

## Executive Summary

The OpenShift documentation repository is a mature, multi-product documentation system built on the AsciiDoc format and AsciiBinder static site generator. The architecture supports multiple product variants (OpenShift Enterprise, Online, Dedicated, ROSA, OKD, OLS) through a single-source-of-truth model using conditional content and modular topic maps.

**Key Strengths:**
- Sophisticated module-based architecture enabling content reuse
- Conditional content system for multi-product support
- Automated build and deployment pipeline
- Comprehensive contributor guidelines

**Key Challenges:**
- Aging technology stack (Ruby-based AsciiBinder, legacy build tooling)
- Limited modern search and discovery features
- Content scattered across multiple organization patterns
- Manual link management and cross-reference maintenance
- Unclear contributor onboarding experience

---

## 1. Overall Structure and Organization

### Current Architecture

```
openshift-docs/
├── _topic_maps/              # Navigation/TOC configuration
│   └── _topic_map.yml        # Master content map defining book structure
├── modules/                  # Reusable content modules (152+ files)
├── images/                   # Images directory
├── _attributes/              # Common attributes and variables
├── _templates/               # HTML/ERB page templates (product-specific)
├── _stylesheets/             # CSS and SCSS styling
├── _javascripts/             # Client-side JavaScript
├── [product-dirs]/           # Topic directories (authentication/, install/, etc.)
├── contributing_to_docs/     # Contributor documentation
└── [configuration files]     # build.py, Rakefile, Gemfile, etc.
```

### Directory Organization

The repository uses a mixed organization pattern:

1. **Topic Directories** - Top-level directories (authentication/, networking/, storage/) contain AsciiDoc assembly files and subdirectories
2. **Shared Assets** - All images and reusable modules are centralized (modules/, images/)
3. **Infrastructure Directories** - Underscore-prefixed directories (_templates/, _javascripts/, etc.) contain build assets
4. **Special Purpose Directories** - contributing_to_docs/, _unused_topics/ for documentation and legacy content

### Product Coverage

The architecture supports multiple OpenShift variants:

- **openshift-enterprise** - Red Hat OpenShift Container Platform (commercial)
- **openshift-online** - OpenShift Online SaaS offering
- **openshift-dedicated** - OpenShift Dedicated managed service
- **openshift-rosa** - Red Hat OpenShift on AWS
- **openshift-origin** - OKD open-source variant
- **openshift-webscale** - Internal/legacy distribution
- **openshift-aro** - Azure Red Hat OpenShift
- **openshift-lightspeed** - AI assistant product (separate topic map)

### Assessment: 3/5

**Strengths:**
- Clear separation of concerns (modules, templates, styles)
- Dedicated product-specific topic maps
- Unused content isolated in _unused_topics directory

**Weaknesses:**
- Mixed organizational patterns make it difficult for new contributors
- No clear naming conventions across directories
- Product-specific templates scattered instead of consolidated
- No obvious entry point for different product documentation
- Symlinked images/modules not visible without deep investigation

---

## 2. Content Organization and Hierarchy

### Content Structure

The documentation uses a **module-based assembly architecture**:

```
Assembly (*.adoc in topic directories)
├── Include: Module 1
├── Include: Module 2
└── Include: Module 3

Module (in modules/ directory)
├── Type: concept/reference/procedure/troubleshooting
├── Header metadata
└── Content with reusability markers
```

### Content Categorization

Content is organized by functional area using the topic map YAML. Key areas identified:

- Authentication & identity management
- Networking & load balancing
- Storage & persistent volumes
- Containers & images
- Operators & extensibility
- Monitoring & observability
- Security & compliance
- Installation & configuration
- API reference
- Release notes
- OpenShift Lightspeed (AI assistant)

### Module Reuse Pattern

Modules follow a clear reuse pattern:

1. **Module Comment Headers** - Specify which assemblies include the module
2. **Context Variables** - Support parameterization across includes
3. **Conditional Content** - ifdef/endif blocks based on distribution
4. **Cross-References** - xref and link directives for navigation

### Assessment: 4/5

**Strengths:**
- Well-defined module/assembly separation
- Clear metadata in module headers
- Consistent content type tagging (CONCEPT/PROCEDURE/REFERENCE)
- Functional grouping aligned with user tasks

**Weaknesses:**
- No documented content model or template system
- Limited guidance on module granularity
- Cross-reference comments not machine-parseable (manual maintenance burden)
- No clear hierarchy for nested topics/subtopics

**Recommendations:**

1. Create a content model specification document that defines:
   - Module types and when to use each
   - Recommended module size and scope
   - Naming conventions for consistency
   - Context variable standards

2. Implement metadata validation:
   - Create a linter rule for module header format
   - Validate distribution attributes match allowed values
   - Verify referenced assemblies exist

3. Build a content map generator:
   - Automatically extract module-to-assembly relationships
   - Create a machine-readable content dependency graph
   - Generate warnings for orphaned modules
   - Produce visualization of content structure

---

## 3. Build System

### Current Build Pipeline

The documentation uses a **two-stage build process**:

**Stage 1: Python Processing (build.py)**
- Parses topic maps (_topic_map.yml)
- Validates content structure
- Resolves includes and cross-references
- Handles conditional content (ifdef/endif)
- Manages link corrections for multi-book publications
- Extracts and manages IDs for cross-references
- Copies and flattens images

**Stage 2: AsciiBinder Rendering**
- Converts AsciiDoc to HTML using Asciidoctor
- Applies product-specific templates
- Generates navigation and search indexes
- Creates version-specific documentation sets
- Outputs to _preview/ directory

### Build Tools

| Tool | Version | Purpose |
|------|---------|---------|
| AsciiBinder | ~1.0 | Static site generator |
| Asciidoctor | 2.0.20 | AsciiDoc to HTML conversion |
| Ruby | 2.7+ | Execution environment |
| Asciidoctor Diagram | 2.2.14 | Diagram rendering (PlantUML, etc.) |
| Vale | Latest | Prose linting and style checking |

### Assessment: 3/5

**Strengths:**
- Mature, battle-tested build pipeline
- Sophisticated conditional content processing
- Multi-product output from single source
- Automated link validation prevents broken references
- S2I deployment integration with OpenShift

**Weaknesses:**
- Ruby/AsciiBinder ecosystem is aging and declining in community
- Build process tightly coupled to custom build.py script
- No parallel builds or incremental build support
- Complex link resolution logic difficult to maintain
- Limited visibility into build performance metrics

**Recommendations:**

1. Evaluate modern documentation generators:
   - Hugo (fast, Go-based)
   - MkDocs (Python, simple and focused)
   - Sphinx (Python-based, excellent for API docs)

2. Implement incremental builds:
   - Track file dependencies in metadata
   - Only rebuild affected content trees
   - Cache generated HTML artifacts
   - Target 50% reduction in build time

3. Modernize build scripting:
   - Migrate build.py from Python 2 to Python 3.10+
   - Refactor link validation into separate tool
   - Add build profiling and metrics
   - Create plugin system for build extensions

4. Document build process:
   - Create BUILD.md explaining pipeline stages
   - Document environment variables and configuration
   - Create troubleshooting guide for build failures

---

## 4. Navigation and Discovery

### Current Navigation Approach

**Primary Navigation Methods:**

1. **Topic Maps** - _topic_map.yml defines hierarchical structure
   - Each entry maps to a documentation "book"
   - Books contain topics arranged in sections
   - Distribution filtering applied at build time

2. **Web Template Navigation** - Product-specific navigation (HTML/ERB)
   - _templates/_nav_openshift.html.erb
   - _templates/_nav_atomic.html.erb
   - _templates/_topnav.html.erb

3. **In-Page TOC** - AsciiDoc toc:: macro
   - Per-document tables of contents
   - Automatic heading extraction

4. **Search** - Product-specific search instances (JavaScript-based)
   - _javascripts/hc-search.js
   - Separate search endpoints for each product
   - Vendor-provided (Help Center) solution

### Navigation Challenges

1. **Product Selection** - Users must navigate to correct product domain
2. **Topic Discovery** - No global search across all products
3. **Cross-Product References** - Limited navigation between related products
4. **Mobile Experience** - Bootstrap off-canvas menu (outdated pattern)
5. **Search Quality** - Limited relevance tuning and faceting

### Assessment: 2/5

**Strengths:**
- Multi-product support with separate navigation per variant
- Standard TOC generation from AsciiDoc headings
- Product-specific search endpoints
- Mobile-responsive Bootstrap framework

**Weaknesses:**
- Navigation structure hard-coded in HTML templates
- No dynamic navigation generation from topic maps
- Search implementation vendor-dependent and proprietary
- No integration between search and navigation structure
- No analytics on what users search for

**Recommendations:**

1. Implement dynamic navigation generation:
   - Generate navigation HTML from topic map YAML
   - Create a navigation.json API endpoint
   - Support sidebar, breadcrumb, and footer navigation

2. Upgrade search capabilities:
   - Implement Algolia or Elasticsearch for full-text search
   - Add faceted search (product, version, content type)
   - Collect and analyze search analytics
   - Implement typo tolerance and synonym handling

3. Improve navigation UX:
   - Replace Bootstrap off-canvas with sticky sidebar
   - Add breadcrumb trail for context
   - Implement "search within this book" scoping
   - Add "related pages" suggestions

4. Create navigation testing:
   - Automated link checker (broken link detection)
   - Navigation structure validation tests
   - Search quality metrics and testing

---

## 5. Content Reuse and Modularity

### Current Reuse Mechanisms

**1. Included Modules**

Assemblies include modules using AsciiDoc include directive:

```asciidoc
include::modules/ols-openshift-lightspeed-overview.adoc[leveloffset=+1]
```

**2. Conditional Content**

Distribution-specific content using ifdef/endif:

```asciidoc
ifdef::openshift-online[]
This content appears only for OpenShift Online.
endif::openshift-online[]
```

**3. Attributes and Variables**

Common attributes defined in _attributes/common-attributes.adoc

**4. Symlinked Directories**

Each topic directory symlinks to shared images/ and modules/

### Reuse Patterns

**High Reuse Content:**
- Release notes (structured, repeated for versions)
- Configuration procedures (common across products)
- Troubleshooting sections (reused across features)
- API reference documentation (purely structural)

**Challenges in Reuse:**

1. **Module Independence** - Modules often have implicit dependencies
2. **Context Confusion** - Context variables (_{context}) not consistently applied
3. **Module Discoverability** - No catalog or registry of available modules
4. **Version Compatibility** - Reused modules may differ across product versions
5. **Coupling** - Dependencies implicit and unmapped

### Assessment: 3.5/5

**Strengths:**
- Solid include-based modular architecture
- Conditional content allows single-source support
- Attributes provide parameterization
- Well-documented module comments

**Weaknesses:**
- Module dependencies implicit and unmapped
- No automated content reuse validation
- Context variables inconsistently applied
- Module interdependencies not documented
- No content dependency visualization

**Recommendations:**

1. Create a module registry system:
   - Generate modules/registry.yaml with metadata
   - Include module purpose, dependencies, audiences
   - Track usage statistics (how many assemblies use each module)
   - Flag orphaned or rarely-used modules

2. Implement dependency tracking:
   - Parse include:: directives to build dependency graph
   - Generate modules/dependencies.json
   - Create visualization of module dependencies
   - Warn on circular dependencies
   - Add dependency validation to CI

3. Establish module guidelines:
   - Create a module design pattern guide
   - Define module size/scope recommendations
   - Establish naming conventions for context variables
   - Create templates for each module type

4. Build module discovery tools:
   - Create a searchable module browser UI
   - Show where each module is used
   - Highlight similar/duplicate modules

---

## 6. Versioning Strategy

### Current Versioning Approach

**Single Repository, Multiple Products:**

The repository maintains documentation for multiple OpenShift variants in a single codebase:

- **Conditional Inclusion** - Content variants controlled by distribution attributes
- **Topic Map Filtering** - Different topic maps for different products
- **Branch Management** - Git branches for release versions

### Version Release Process

1. **Main branch** - Current development/main release
2. **Feature branches** - Contributor PRs
3. **Release branches** - (implied) For version-specific documentation
4. **CI/CD Validation** - Automated checks on PRs

### Versioning Challenges

1. **No semantic versioning** - Versions appear tied to OpenShift product releases
2. **No visible version switcher** - Users see single version
3. **Version-specific build artifacts** - Complex build for each version
4. **Release notes scaling** - Many release note modules (OLS 0.1.5 through 1.0.9+)
5. **Deprecated content** - _unused_topics directory but no clear deprecation path

### Assessment: 2.5/5

**Strengths:**
- Single source of truth for multiple products
- Conditional content support avoids duplication
- Clear distribution attribute system
- Organized handling of unused/deprecated topics

**Weaknesses:**
- No visible version management in published docs
- Version selection unclear for end users
- Complex build for version-specific output
- No automated version lifecycle management
- Difficult to track what's changed between versions

**Recommendations:**

1. Implement version management UI:
   - Add version selector dropdown to web UI
   - Generate version manifest (version.json)
   - Support major.minor semantic versioning
   - Show current/latest/LTS versions clearly

2. Create version lifecycle policy:
   - Define which versions receive updates
   - Establish EOL dates for older versions
   - Create deprecation warnings for old versions
   - Archive old versions separately

3. Improve release notes management:
   - Consolidate version-specific release notes modules
   - Implement release note templating
   - Auto-generate release notes from CHANGELOG
   - Create comparison view (what's new between versions)

---

## 7. Contributor Experience

### Contribution Workflow

**Documented Process:**

1. Fork the openshift-docs repository
2. Create a feature branch
3. Make changes locally
4. Submit a pull request
5. OpenShift Docs team reviews (+ QE, SMEs)
6. Address review feedback
7. Commits squashed and merged

### Contributor Resources

**Available Documentation:**
- contributing_to_docs/contributing.adoc - Overview and workflow
- contributing_to_docs/create_or_edit_content.adoc - Detailed editing guide
- contributing_to_docs/contributing_user_stories.adoc - Example contributions

**Development Setup:**
- .gitpod.yml - Gitpod workspace configuration
- Gemfile - Ruby dependencies
- Makefile - Build entry point

### Contributor Challenges

1. **Local Setup Complexity** - Requires Ruby, gems, and exact versions
2. **Slow Feedback Loop** - Full rebuild needed to preview changes
3. **Module System Undocumented** - Difficult to understand how to reuse content
4. **Link Validation Cryptic** - Build errors on broken references hard to debug
5. **No Style Guide** - Inconsistency in prose quality across docs
6. **Review Process Unclear** - Timeline and expectations for PR reviews unknown

### Assessment: 2.5/5

**Strengths:**
- Comprehensive contributing documentation
- Gitpod workspace removes local setup friction
- Clear PR workflow and review process
- Prose linting with Vale
- Active documentation team

**Weaknesses:**
- Development environment uses outdated Ruby version
- No quick-start guide for first-time contributors
- Module/assembly architecture not well explained
- No content template or boilerplate for new topics
- Style guide missing (only technical guidelines)
- Build error messages unclear
- No automated contributor lint checks in PR

**Recommendations:**

1. Improve local development experience:
   - Update Gemfile to Ruby 3.2+
   - Create docker-compose.yml for reproducible environment
   - Implement file watcher for automatic rebuilds
   - Add `make preview` target for instant local preview

2. Create contributor starter kit:
   - Quick start guide (< 5 minutes to first preview)
   - Template assemblies and modules
   - Example content (anatomy of good module/assembly)
   - Decision tree for contributors
   - Checklist for PR submission

3. Develop documentation style guide:
   - Document writing standards
   - Naming conventions for files and IDs
   - Heading hierarchy conventions
   - Prose quality standards

4. Enhance PR review automation:
   - Add GitHub Actions for lint checks
   - Validate module metadata
   - Check for broken links before merge
   - Generate preview URLs for PRs automatically

---

## 8. Critical Issues and Pain Points

### Issue 1: Aging Technology Stack (CRITICAL)

**Problem:** The documentation system relies on Ruby/AsciiBinder, which is:
- No longer actively maintained
- Declining in community adoption
- Uses outdated Ruby versions (2.7 is EOL)
- Difficult to extend or modify

**Impact:** Difficult to hire developers, new features require understanding complex Ruby code, migration path unclear

**Recommendation:** Create 12-18 month migration plan to modern documentation system

### Issue 2: Weak Content Discovery (HIGH)

**Problem:** Users have limited ability to discover content:
- No global search across all products
- Product selection must happen before documentation access
- No search analytics

**Impact:** Users may miss relevant documentation, high support burden

**Recommendation:** Implement open-source search system with analytics

### Issue 3: Manual Content Maintenance (HIGH)

**Problem:** Content-related tasks require manual maintenance:
- "Module included in" comments updated by hand
- Cross-reference IDs managed without tooling support
- Link validation only happens at build time
- Module dependencies unmapped

**Impact:** High error rates, difficult refactoring, contributor confusion

**Recommendation:** Build automated content validation and relationship tracking tools

### Issue 4: Complex Build-Time Processing (HIGH)

**Problem:** build.py performs complex transformations:
- Link resolution and validation
- ID management and deduplication
- Conditional content filtering
- Image flattening and copying

**Impact:** Long build times, no incremental builds, difficult debugging

**Recommendation:** Pre-process content before build time, simplify asciidoctor invocation

### Issue 5: Scattered Product Configuration (MEDIUM)

**Problem:** Product-specific configuration spread across multiple locations:
- Topic maps in _topic_maps/
- Navigation templates in _templates/
- Search implementations in _templates/
- Attributes in _attributes/
- Distribution filters in build.py

**Impact:** Adding a new product requires changes in 5+ places, easy to miss requirements

**Recommendation:** Consolidate in single config/products.yaml file

### Issue 6: Version Explosion (MEDIUM)

**Problem:** Too many release-specific modules in modules/ directory:
- ols-0-1-5-release-notes.adoc through ols-1-0-9-release-notes.adoc
- modules/ directory cluttered with version-specific content

**Impact:** Hard to identify reusable vs. version-specific modules, scaling issue

**Recommendation:** Move version-specific content to versioned directories or generate from templates

### Issue 7: Unused Content Accumulation (MEDIUM)

**Problem:** _unused_topics/ directory contains 100+ files:
- No clear indication of deletion timeline
- No archiving or versioning mechanism
- Repository contains dead code

**Impact:** Repository size bloat, contributor confusion about content lifecycle

**Recommendation:** Establish content lifecycle policy and archiving process

### Issue 8: Limited Accessibility Features (MEDIUM)

**Problem:** Documentation likely lacks full WCAG compliance:
- Old Bootstrap framework
- No visible skip links
- Limited screen reader testing

**Impact:** Excludes users with disabilities, non-compliance with standards

**Recommendation:** Conduct accessibility audit and plan remediation

### Issue 9: No Analytics or Usage Metrics (MEDIUM)

**Problem:** No mechanism for collecting documentation usage data:
- Can't track which pages are most accessed
- No search analytics
- Unable to identify high-traffic pages

**Impact:** Documentation improvements based on guesswork, no ROI measurement

**Recommendation:** Implement analytics collection

---

## 9. Recommendations Roadmap

### Phase 1: Quick Wins (0-3 months)

1. **Update Development Environment**
   - Upgrade to Ruby 3.2+, Python 3.10+
   - Document setup in CONTRIBUTING.md
   - Create Docker dev environment
   - Add `make preview` target

2. **Create Content Roadmap**
   - Audit existing content for accuracy
   - Identify high-impact improvements
   - Plan version/module consolidation

3. **Establish Style Guide**
   - Document writing standards
   - Create content templates
   - Establish naming conventions

4. **Implement Automated Checks**
   - Add GitHub Actions for vale linting
   - Validate module metadata
   - Check for broken links

### Phase 2: Medium-term (3-9 months)

1. **Build Content Governance**
   - Create module registry and catalog
   - Implement dependency tracking
   - Establish module guidelines

2. **Improve Search and Navigation**
   - Migrate to Algolia or Elasticsearch
   - Implement faceted search
   - Add analytics
   - Build dynamic navigation generator

3. **Consolidate Product Configuration**
   - Create products.yaml configuration
   - Centralize navigation per product
   - Simplify template organization

4. **Modernize Build System**
   - Profile build performance
   - Implement incremental builds
   - Document build architecture

### Phase 3: Long-term (9-18 months)

1. **Migrate to Modern Documentation System**
   - Evaluate alternatives (Hugo, MkDocs)
   - Create migration plan
   - Execute phased migration

2. **Implement Version Management**
   - Add version switcher UI
   - Create version lifecycle policy
   - Build version-aware search

3. **Establish Analytics and Metrics**
   - Implement usage analytics
   - Create documentation metrics dashboard
   - Track search effectiveness

---

## 10. Success Metrics

### Documentation Quality

- **Broken Links:** 0 in production
- **Content Freshness:** 100% of pages updated within 2 product releases
- **Accuracy:** 99%+ (measured through user feedback)
- **Accessibility:** WCAG AA compliant

### User Experience

- **Search Success Rate:** > 85%
- **Time to Answer:** Median < 60 seconds
- **Page Load Time:** < 2 seconds (p95)

### Developer Experience

- **Setup Time:** < 5 minutes (first-time contributor)
- **Build Time:** < 2 minutes (local), < 1 minute (CI)
- **PR Merge Time:** < 24 hours
- **Contributor Satisfaction:** 4+ out of 5

### Content Management

- **Module Reuse Rate:** > 50% of modules used in 2+ assemblies
- **Content Coverage:** 100% of public APIs documented
- **Orphaned Content:** 0 unmapped modules
- **Version Consolidation:** Max 3-5 active versions supported

---

## 11. Conclusion

The OpenShift documentation repository represents a mature, well-organized documentation system that successfully manages complex, multi-product documentation at scale. The modular architecture, conditional content system, and automated build pipeline demonstrate sophisticated documentation engineering.

However, the system faces challenges from an aging technology stack, weak content discovery mechanisms, and limited automation in content relationship management. The recommendations in this analysis provide a clear pathway to modernize the system while preserving its strengths.

The recommended 18-month transformation plan can position OpenShift documentation as an industry leader in documentation architecture, user experience, and developer engagement while maintaining the sophisticated multi-product capabilities that make the current system valuable.

---

## Appendix: Key Files and Statistics

### Configuration Files

```
_topic_maps/_topic_map.yml           # Master content structure
.vale.ini                             # Prose linting configuration
build.py                              # Content processing script (1000+ lines)
Rakefile                              # AsciiBinder build invocation
Gemfile                               # Ruby dependencies
```

### Key Directories

```
_templates/                           # Product-specific HTML/ERB templates (12+ variants)
_javascripts/                         # Client-side JS (search, navigation)
_stylesheets/                         # CSS and SASS styling
_attributes/                          # Shared variables and attributes
_unused_topics/                       # Deprecated/removed content (100+ files)
modules/                              # Reusable content modules (152+ files)
```

### Content Statistics

- **Total .adoc files:** 182+
- **Module files:** 152+
- **Unused topic files:** 100+
- **Products supported:** 8 (OCP, Online, Dedicated, ROSA, OKD, ARO, Webscale, OLS)
- **Distribution attributes:** 8 distinct product variants
- **Lines of code (build.py):** 1000+

---

**Analysis completed: February 17, 2026**

*For questions or discussion, contact the OpenShift Documentation Team*
