## Stand alone components: (components that only include MUI components)
* Spinner
* SnackBar
* SearchBar
* ScrollToTop
* LoadMoreButton
* AdminButtons
* DeleteFeedDialogButton
* LogoIcon
* LoggedIn
* LoggedOut
* Footer
* DynamicBackgroundContainer


## Components depending on other components: (Components that include both MUI components and other custom components) 
* Banner. Depends on:
* * DynamicBackgroundContainer
* AuthorResult. Depends on:
* * DynamicBackgroundContainer
* AboutFooter. Depends on:
* * LogoIcon
* Post. Depends on:
* * AdminButtons
* ExistingFeedList. Depends on:
* * DeleteFeedDialogButton
* HelpPopoverButton. Depends on:
* * PopupState (imported from ‘material-ui-popup-state’
* Login. Depends on:
* * LoggedIn
* * LoggedOut
* Posts. Depends on:
* * Timeline
* DesktopHeader. Depends on:
* * LogoIcon
* * Login
* MobileHeader. Depends on:
* * LogoIcon
* * Login
* * Footer
* Header. Depends on:
* * MobileHeader
* * DesktopHeader
* SearchPage. Depends on:
* * AuthorResult
* * Timeline
* * SearchBar
* * Spinner
* Timeline. Depends on:
* * Post
* * Spinner
* * LoadMoreButton
