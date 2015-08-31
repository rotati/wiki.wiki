# Development Convention and Consistency

## Git

There are two major branches in our development, `stable` and `master`.

`stable`: used to deploy to `production`
`master`: used to deploy to `staging`

### Urgent bug fix

- A new branch must be created from `stable` branch
- The new branch must be merged into `stable` 
- Deploy to `staging` and have a thourough test
- Deploy to `production` and have another thourough test

### Medium and Low priority bug fix

- A new branch must be created from `master`
- The new branch must be merged into `stable` 
- Deploy to `staging` and have a thourough test
- Wait until deployment date and deploy with new features

Note: use dash('-') seperated for new branch name rather than underscore('_')

For example:

```
git checkout -b your-new-branch-name
```

## Specs & Rubocop

All projects at [Rotati](http://www.rotati.com/) must make sure that all specs and [rubocop](https://github.com/bbatsov/rubocop) are pass before sending pull request. Check out [our development workflow for more detail](https://github.com/rotati/wiki/wiki/Rotati-Development-Workflow).

## Activities

1. Daily stand up meeting at 1:30
2. Retrospective meeting every sprint


For more, visit our [Wiki Pages](https://github.com/rotati/wiki/wiki)