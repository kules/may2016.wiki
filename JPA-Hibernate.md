### Annotations

* _[@Entity](https://docs.oracle.com/cd/E16439_01/doc.1013/e13981/undejbs003.htm)_
* Primary key
  * _[@ID](https://www.objectdb.com/java/jpa/entity/id)_ - value must be set by the application
  * _@GeneratedValue_ - set automatically
  * Composite primary key - multiple primary keys
    * JPA requires a special _@IDClass_ containing the primary key fields.
  * An alternative to the composite primary key is to use an embedded primary key.
    * _@EmbeddedId_ - the id field
    * _@Embeddable_ - the embeddable class

### Caching
* [First level cache](https://howtodoinjava.com/hibernate/understanding-hibernate-first-level-cache-with-example/) - enabled by default and can't be disabled.
