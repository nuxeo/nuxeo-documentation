---
"ft:title": "December 2026"
"ft:originId": "nuxeo_studio_studio-updates-2026-12_index"
---
<!-- source: studio\studio-updates-2026-12\index.html -->

## Improvements

### Marketplace Groups: Share Packages with Trusted Organizations
Marketplace Groups let you share packages with selected customer or partner organizations without making them publicly discoverable. Package publishers can now control exactly who can access and use their extensions.

**What Changed:**
Previously, packages on the Marketplace were either completely public (visible to everyone) or completely private (visible only to your organization). Marketplace Groups introduce a middle ground: you can now share packages with specific groups of organizations while keeping them hidden from the general public marketplace.

**Impact:**
Publishers can share industry-specific or specialized extensions with trusted peer networks and partner groups without exposing them to every customer. Organizations get a secure, governed alternative to sharing packages via email or zip files. This makes it easier and safer for teams to reuse solutions across your partner ecosystem while maintaining control over who has access.

## Bug fixes

### Directory Resolver Configuration Now Preserved for Inherited Fields
Directory resolver settings are now correctly retained when inherited Studio Directory fields are used as predicates in page providers, even when those fields come from dependent Studio projects.

**What Changed:**
When a Studio Directory field was inherited from another project and then used as a predicate in a page provider, the directory resolver configuration would be lost. The resolver information is now properly preserved throughout the inheritance chain, ensuring inherited fields work correctly in all contexts.

**Impact:**
Developers using inherited fields in page provider predicates no longer encounter missing or misconfigured directory resolvers. Inherited field behavior is now consistent and predictable, reducing the need for workarounds or manual configuration fixes.
