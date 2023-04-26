# Purpose

This is our fork of the Alertmanager. Its purpose is to help us move forward with both the Grafana and Alertmanager development by testing out features we might need with a higher degree of urgency than upstream (prometheus/alertmanager).

It is not meant to be a replacement for upstream but more of an avenue that encourages us to explore and feel more comfortable with the Alertmanager codebase.

# Update (sync with upstream) guide

When upgrading, we prefer to bring the `main` branch up to date and then re-add our changes to our top. For this to work cleanly, we need each feature that has not been upstreamed yet to be compacted into a single commit that you can then cherry-pick through a pull request once you've fast-forwarded `main`.

Let's go ahead and guide you step by step:

1. In https://github.com/grafana/prometheus-alertmanager, click the ["Sync fork"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) and make sure you discard all commits. These commits should match 1:1 the number of features we have not upstreamed yet and should still be on their dedicated feature branches. Refer to the list of feature branches to get an understanding of what feature branches you'll need to re-introduce.
2. Now that `main` is in sync with upstream, we want to introduce our changes 1 by 1.
3. For each feature branch, re-create a pull request by cherry-picking the commit of the change into a new branch. Make sure to resolve conflicts as much as possible.
4. Merge into `main` and ensure it is all squash into a single commit if there's more than one on the feature branch.
4. You're done 🎉


## Active Feature Branches
- `feature/errors-in-notifications` with https://github.com/grafana/prometheus-alertmanager/pull/31


