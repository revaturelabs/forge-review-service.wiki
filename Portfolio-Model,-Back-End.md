## Portfolio Model, Back End
The **Portfolio** model is an extremely loosely associated list of **PortfolioItems** that represent sections, each with one, or more, sub-items.

### PortfolioItems
**PortfolioItems** represent portfolio sections such as "About Me", "Projects", "Industry Equivalency", and "Education". Each **PortfolioItems** contains a list of entries in the section. For example, the "Education" **PortfolioItems** would contain a list of **Education** objects. These **Education** items have variables for university, graduation, major, minor, and degree. This allows each section to have multiple entries.

Below are several annotations which allow the relationship between Portfolio and its Portfolio Items to be maintained by JPA and managed by Jackson

| Provider | Annotation | Explanation|
| ------ | ------ |------------------|
| Jackson| @JsonMangedReference | forward part of the relationship that serializes|
| Jackson | @JsonBackReference |backward part of the relationship that Jackson will skip on item serialization|
| JPA | @DiscriminatorColumn | Class level annotation that creates a column on the superclass item that differentiates the subclasses based on the specified value|
| JPA | @DiscriminatorValue|  Class level annotation that gives a value for the subclass used in the discriminator column|
| JPA | @Inheritance | Class level annotation that allows JPA to manage the subclass items as a join table with the superclass based on the specified type. This project uses joined table inheritance|

### Extensibility
Sections may be freely added to, or removed, from the model according to what is required, without affecting the **Portfolio**'s maintainability. This can be done during **Portfolio** creation on the front end.