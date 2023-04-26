# Purpose

This is our fork of the Alertmanager. Its purpose is to help us move forward with both the Grafana and Alertmanager development by testing out features we might need with a higher degree of urgency than upstream (prometheus/alertmanager).

It is not meant to be a replacement for upstream but more of an avenue that encourages us to explore and feel more comfortable with the Alertmanager codebase.

# Update (sync with upstream) guide

When upgrading, we prefer to bring the `main` branch up to date and then re-add our changes to our top. For this to work cleanly, we need each feature that has not been upstreamed yet to be compacted into a single commit that you can then introduce through a pull request once you've fast-forwarded `main`.

