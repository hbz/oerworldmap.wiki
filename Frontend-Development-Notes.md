# Logging

Used library: https://github.com/pimterry/loglevel

To activate logging, execute `log.enableAll()` in the console (logging level is saved in LocalStorage). To keep the logging output clear, prefix all debug messages with the behaviour name in all-caps. Only leave logging messages in the commits if they are needed for clarification of what is going on in the long term. Use log.debug() for longterm logging.

# Behaviour Attachment

When content is shown in a modal, behaviours are attached afterwards for three reasons:
- order of attachment doesn't matter this way  
(otherwise if app attachment happens before others, the markup misses the rest)
- better performance when content isn't send to modal on load
- some behaviours might need the elements to be visible

**10.10.2016** Moving away from planed attribute logic with `[data-attache~="foo"] [data-behaviour~="foo"]`, that was introduced with form widgets to keep them from being attached before forms are moved to modal. Therefore introduced a general `[data-dont-behave]` attribute to leave out markup during attaching. This is easier to implement completely because less markup needs to be touched.
