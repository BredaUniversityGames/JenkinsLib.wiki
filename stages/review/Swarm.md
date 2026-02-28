# review.swarm()

Creates Helix Swarm code reviews automatically from Perforce changelists via the Swarm REST API (v9).

## Usage

```groovy
stages {
    vcs.perforce()
    build.ue5()
    review.swarm()
    notify.discord()
}
```

> **Note:** Requires `vcs.perforce()` — uses the Perforce credential and changelist from context.

## Prerequisites

- A Helix Swarm server accessible from the Jenkins agent
- The Perforce credential (from `vcs.perforce()`) must have Swarm access

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `SWARM_URL` | _(empty)_ | Swarm server URL (e.g., `https://swarm.buas.nl`) |
| `SWARM_USER` | _(empty)_ | Swarm user ID |

## How It Works

1. Creates a Perforce ticket using the `vcs.perforce()` credential
2. Creates a new Swarm review for the current changelist
3. Sets `ctx.reviewId`, `ctx.reviewAuthor`, and `ctx.swarmUrl` for notification modules

## Direct-Use Methods

Available on the `review` object for advanced usage:

| Method | Description |
| --- | --- |
| `review.createReview(config)` | Create a review from a changelist |
| `review.upVote(config)` | Upvote a review |
| `review.downVote(config)` | Downvote a review |
| `review.comment(config)` | Add a comment to a review |
| `review.setState(config)` | Set review state |
| `review.needsReview(config)` | Set state to "needsReview" |
| `review.needsRevision(config)` | Set state to "needsRevision" |
| `review.approve(config)` | Approve a review |
| `review.archive(config)` | Archive a review |
| `review.reject(config)` | Reject a review |
| `review.getParticipantsOfGroup(name, groups)` | Get Swarm IDs for a group |
| `review.getParticipantsOfGroups(names, groups)` | Get Swarm IDs for multiple groups |

## Groups Integration

See [Architecture - Groups System](../Architecture#groups-system-swarmdiscord-integration) for the JSON groups format used with Swarm participant management.
