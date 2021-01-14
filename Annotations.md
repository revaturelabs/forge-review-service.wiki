This project relies on several key annotations which allow Hibernate to persist Portfolios, the PortfolioItems superclass and all it's sub classes as well as subclass relationships with native sql and jpa repository

| Provider | Annotation | Explanation|
| ------ | ------ |------------------|
| Jackson| @JsonMangedReference | forward part of the relationship that serializes|
| Jackson | @JsonBackReference |backward part of the relationship that Jackson will skip on item serialization|
| JPA | @DiscriminatorColumn | Class level annotation that creates a column on the superclass item that differentiates the subclasses based on the specified value|
| JPA | @DiscriminatorValue|  Class level annotation that gives a value for the subclass used in the discriminator column|
| JPA | @Inheritance | Class level annotation that allows JPA to manage the subclass items as a join table with the superclass based on the specified type. This project uses joined table inheritance|