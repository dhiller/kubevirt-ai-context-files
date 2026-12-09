# Source File Header Guidelines

## Scope and Precedence

This is local agent workflow for choosing source file headers, not a claim of
upstream project policy or authorization to change licensing.

Before creating a source file or changing its header:

1. Check applicable agent guidance, contributor documentation, `LICENSE`,
   `NOTICE`, boilerplate templates, and header verification tooling. Follow the
   repository's documented requirements first.
2. Inspect representative, non-generated files in the same component. Do not
   blindly copy a year from a neighboring file or treat mixed historical headers
   as an enforced requirement.
3. Preserve the applicable license and ownership. Never apply KubeVirt attribution
   to third-party code or use this fallback to relicense another project.

## KubeVirt Fallback

When no repository-specific header requirement exists for a new KubeVirt-owned
source file, use `Copyright the KubeVirt Authors.` without a year or year range,
and include the complete standard Apache 2.0 file-header notice:

```go
/*
 * This file is part of the KubeVirt project
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 * Copyright the KubeVirt Authors.
 *
 */
```

Keep the entire notice, including the license URL, warranty disclaimer, and
limitations language; do not reduce it to an SPDX identifier or a copyright line
alone. The complete Apache 2.0 license terms belong in the repository's `LICENSE`
file, not repeated in every source file.

Adapt the comment syntax to the file type while preserving the notice's wording.
Respect required shebangs, encoding declarations, Go build constraints, and other
file-prefix rules.

## Existing Files and Validation

- Preserve existing copyright years, ownership, and third-party notices during
  unrelated edits. Do not perform a repository-wide header rewrite unless asked.
- For generated files, follow the repository's generator/template workflow rather
  than manually rewriting generated headers.
- Before handoff, check the changed headers against the applicable template,
  verify that the fallback attribution is yearless, and run relevant formatting
  and header checks.
- For header-only changes, keep the file body unchanged. Use compilation checks
  where appropriate, and distinguish those checks from executing tests.
