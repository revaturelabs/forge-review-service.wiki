## Portfolio Model
The **Portfolio** model is an extremely loosely associated list of **PortfolioItems** that represent sections, each with one, or more, sub-items.

### PortfolioItems
**PortfolioItems** represent portfolio sections such as "About Me", "Projects", "Industry Equivalency", and "Education". Each **PortfolioItems** contains a list of entries in the section. For example, the "Education" **PortfolioItems** would contain a list of **Education** objects. These **Education** items have variables for university, graduation, major, minor, and degree. This allows each section to have multiple entries.

### Extensibility
Sections may be freely added to, or removed, from the model according to what is required, without affecting the **Portfolio**'s maintainability. This can be done during **Portfolio** creation by adding **PortfolioItems** to the **Portfolio** portfolioSections list.