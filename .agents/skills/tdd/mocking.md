# When to Mock

Mock at genuine system boundaries only, such as:
- external providers;
- network services;
- time/randomness;
- OS/runtime facilities when a deterministic boundary test is otherwise impractical.

Prefer real temporary Git repositories, files, process boundaries and disposable PostgreSQL for Musubi behavior where applicable. A mocked database cannot qualify actual PostgreSQL behavior.

Do not mock Musubi's own modules merely to prove internal calls occurred. Test the public behavior instead.

If a boundary must be replaced for testing, keep the replacement narrow and make sure the test can still fail for the user-visible, protocol-visible, or authority-visible behavior claimed by the ticket/finding.
