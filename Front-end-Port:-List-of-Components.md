## Stand alone components: (components that only include MUI components)
- [ ] Spinner
- [ ] SnackBar
- [ ] SearchHelp
- [ ] AdminButtons
- [ ] DeleteFeedDialogButton
- [ ] LogoIcon
- [ ] LoggedIn
- [ ] LoggedOut
- [ ] Footer
- [ ] DynamicImage
- [ ] GitHubContributorCard
- [ ] LoadAutoScroll
- [ ] ScrollAction
- [ ] AuthorSearchInput
- [ ] PostSearchInput

## Components depending on other components: (Components that include both MUI components and other custom components) 
- [ ] BannerDynamicItems. Depends on:
  1. [ ] DynamicImage
- [ ] Banner. Depends on:
  - BannerDynamicItems
  - ScrollAction
- [ ] AboutFooter. Depends on:
  - LogoIcon
  - GitHubContributorCard
- [ ] BackToTopButton. Depends on:
  - ScrollAction
- [ ] Post. Depends on:
  - AdminButtons
  - Spinner
- [ ] Timeline. Depends on:
  - Post
  - Spinner
  - LoadAutoScroll
- [ ] Posts. Depends on:
  - Timeline
- [ ] ExistingFeedList. Depends on:
  - DeleteFeedDialogButton
- [ ] HelpPopoverButton. Depends on:
  - PopupState (imported from ‘material-ui-popup-state’
- [ ] Login. Depends on:
  - LoggedIn
  - LoggedOut
- [ ] DesktopHeader. Depends on:
  - LogoIcon
  - Login
- [ ] MobileHeader. Depends on:
  - LogoIcon
  - Login
  - Footer
- [ ] Header. Depends on:
  - MobileHeader
  - DesktopHeader
- [ ] SearchInput. Depends on:
  - AuthorSearchInput
  - PostSearchInput
- [ ] SearchBar. Depends on:
  - SearhInput
  - SearchHelp
- [ ] SearchResults. Depends on:
  - Timeline
  - Spinner
- [ ] SearchPage. Depends on:
  - SearchBar
  - SearchResults
  - BackToTopButton
* Timeline. Depends on:
* * Post
* * Spinner
* * LoadMoreButton
