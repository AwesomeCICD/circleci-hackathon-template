# Customization Guide for CircleCI Employees

This guide helps you adapt this template for specific hackathon events.

---

## Quick Start for Hackathon Setup

### 1. Fork and Rename

1. Fork this repository to AwesomeCICD or your organization
2. Rename it for your event (e.g., `circleci-hackathon-cdmx-2025` or `circleci-hackathon-starter`)
3. Clone to your local machine

### 2. Update Repository References

After renaming, update these references:

**Files to update:**
- `README.md` - Line 7 in Quick Start fork instruction
- `QUICK_START.md` - Line 8 fork command example
- Any other documentation that references the repository name

**Git operations:**
- Update remote URL if needed
- Push to your renamed repository

---

## Files That Need Customization

### Essential Files (Always Customize)

#### 1. `README.md`

**Section: "Need Help?" (Lines ~162-170)**
- Add event-specific details:
  - Event name and dates
  - Physical location (if applicable)
  - Booth location/number
  - Mentorship session times and locations
  - Event-specific Slack/Discord channel
  
**Example:**
```markdown
## 🎯 Getting Help at the Hackathon

### [EVENT NAME] - CircleCI Challenge

- **Dates**: [Month Day-Day, Year]
- **Location**: [Venue Name, City]
- **Mission Briefing**: [Date] at [Time] ([Duration])
- **Live Mentorship**: [Date] at [Time] in [Location]

### Need Help?

1. Visit the **CircleCI booth** at [Location]
2. Attend a **mentorship session** in [Room/Area]
3. Check **CircleCI Documentation**: https://circleci.com/docs/
4. Ask questions in the [#event-channel] Slack channel
```

**Section: "Optional Challenge Mission" (Lines ~240-242)**
- Customize the challenge mission to fit your hackathon theme
- Examples:
  - "Build a sustainable tech solution with CircleCI"
  - "Create an AI-powered developer tool"
  - "Modernize legacy systems with CI/CD"
  - Keep the default "Redesign the SDLC with CircleCI" if it fits

**Example:**
```markdown
**Optional Challenge Mission**: *"[Your Custom Challenge]"* - [Description of what participants should build]. Examples: [2-3 concrete examples].
```

**Section: "Prizes" (Lines ~190-192)**
- Update with actual prize information
- Be specific about what participants can win

**Example:**
```markdown
### Prizes

**Grand Prize**: $5,000 + CircleCI swag pack
**Runner Up**: $2,500 + CircleCI swag pack
**Best Use of CI/CD**: $1,000 + premium CircleCI credits
**All Participants**: CircleCI t-shirt and stickers
```

#### 2. `QUICK_START.md`

**Section: "Need Help?" (Lines ~41-45)**
- Replace generic help with event-specific contact info

**Example:**
```markdown
## Need Help?

**CircleCI Booth** - [Location], [Venue]
**Mentorship Sessions** - [Date], [Room/Area]
**Slack Channel** - #circleci-help
**Documentation** - https://circleci.com/docs/
```

**Footer**
- Add event details back:

```markdown
---

*[Event Name] - [Month Day-Day, Year]*
```

#### 3. `SUBMISSION_TEMPLATE.md`

**Footer (Lines ~197-199)**
- Add event-specific information

**Example:**
```markdown
---

**Hackathon:** [Event Name]
**Dates:** [Month Day-Day, Year]
**Location:** [Venue, City]

Thank you for participating in the CircleCI Hackathon Challenge! 🚀
```

---

## Optional Customizations

### Deployment Targets

If your hackathon has a preferred cloud provider or partnership:

**In `README.md`:**
- Emphasize the preferred deployment option
- Add specific setup instructions for the partner cloud
- Update environment variable examples

**In `.circleci/config.yml`:**
- Consider uncommenting the preferred deployment option by default
- Add comments highlighting the preferred path

### Technology Stack

If your hackathon focuses on specific technologies:

**In `app.py` and `requirements.txt`:**
- Replace Flask with the preferred framework
- Update test examples to match

**In `README.md`:**
- Update "What This Repository Contains" section
- Add language-specific setup instructions

### Additional Resources

**In `README.md` "Additional Resources" section:**
- Add links to event-specific resources
- Include partner documentation
- Link to event schedule and maps

---

## Repository Settings on GitHub

After creating your event-specific fork:

### 1. Repository Description

Update the repository description:
```
CircleCI hackathon starter kit for [Event Name]. Pre-configured pipelines for [cloud providers]. Get building in 5 minutes! 🚀
```

### 2. Repository Topics

Add relevant topics:
- `circleci`
- `hackathon`
- `ci-cd`
- `[your-event-name]`
- `starter-template`

### 3. README Badge

If you want to show CircleCI status on the template itself:

1. Follow this repo in CircleCI
2. Get the badge from Project Settings → Status Badges
3. Add to README.md header

---

## Testing Your Customizations

Before the hackathon:

1. **Fork your customized repo** to a test account
2. **Follow the Quick Start** steps as a participant would
3. **Verify all links** work correctly
4. **Test deployment** to at least one cloud provider
5. **Get feedback** from teammates

---

## Day-of-Event Updates

### Before the Event

- [ ] Add final venue/location details
- [ ] Update mentorship session times
- [ ] Add Slack/Discord channel links
- [ ] Verify all CircleCI integrations work
- [ ] Test the entire participant flow

### During the Event

- [ ] Monitor for issues (check repo issues/discussions)
- [ ] Be ready to push quick fixes
- [ ] Update docs based on common questions

### After the Event

- [ ] Archive or template-ize the event-specific repo
- [ ] Document lessons learned
- [ ] Update this template with improvements

---

## Common Customization Patterns

### Multi-Language Support

If you need to add a Spanish (or other language) version:

1. Create `README.[lang].md` (e.g., `README.es.md`)
2. Translate all content
3. Keep the same structure
4. Update `README.md` to link to translations at the top

### Cloud Provider Partnerships

If you have a cloud sponsor:

1. Move their deployment option to the top of README
2. Create a `DEPLOY_TO_[PROVIDER].md` detailed guide
3. Add their logo to README (with permission)
4. Include sponsor-provided credits/codes

### Prize-Specific Challenges

If prizes are tied to specific features:

1. Create sections for each prize category
2. Add clear judging criteria
3. Link to submission requirements
4. Create `JUDGING_CRITERIA.md` if complex

---

## Version Control Best Practices

### Branching Strategy

1. Keep `main` stable and event-ready
2. Use `dev` branch for testing changes
3. Create event branches: `event/[hackathon-name]`
4. Tag releases: `v1.0-[event-name]`

### Keeping Up-to-Date

Periodically sync improvements back to the template:

```bash
# Add template as remote
git remote add template git@github.com:AwesomeCICD/circleci-hackathon-template.git

# Fetch template updates
git fetch template

# Merge template improvements
git merge template/main
```

---

## Troubleshooting Common Issues

### Participants Can't Fork

- Ensure repo is public
- Check GitHub permissions
- Provide alternative: "Use as Template" button

### CircleCI Not Triggering

- Verify webhook setup
- Check CircleCI org settings
- Test with a simple commit

### Deployment Failing

- Verify example environment variables are correct
- Test each deployment option before the event
- Have troubleshooting docs ready

---

## Support During the Event

### Quick Reference Card

Create a one-pager with:
- Repository URL
- Quick Start steps (1-2-3)
- CircleCI sign-up link
- Booth location
- Mentorship schedule

### FAQ Document

Keep a live FAQ document during the event for:
- Common errors and solutions
- Cloud provider setup issues
- CircleCI configuration questions

---

## Questions?

For questions about customizing this template:
- **Internal Slack**: [Your internal channel]
- **Template Issues**: Open an issue on this repo
- **CircleCI DevRel Team**: [Contact info]

---

**Last Updated**: October 2025
**Maintained By**: CircleCI Developer Relations Team

