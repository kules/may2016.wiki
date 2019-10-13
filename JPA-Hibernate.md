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

### Default Fetch Type
* OneToMany: LAZY
* ManyToOne: EAGER
* ManyToMany: LAZY
* OneToOne: EAGER

### Caching
* [First level cache](https://howtodoinjava.com/hibernate/understanding-hibernate-first-level-cache-with-example/) - enabled by default and can't be disabled. When we query an entity first time, it is retrieved from the database and stored in the first level cache associated with the hibernate session. If we query the same object again with the same session object, it will be loaded from cache and no sql query will be executed.

![](https://howtodoinjava.com/wp-content/uploads/hibernate_first_level_cache.jpg)
* [Second Level Cache](https://www.baeldung.com/hibernate-second-level-cache) -  second-level cache is SessionFactory-scoped, meaning it is shared by all sessions created with the same session factory. 

  In order to make an entity eligible for second-level caching, we annotate it with Hibernate specific @org.hibernate.annotations.Cache annotation and specify a cache concurrency strategy.
  * READ_ONLY
  * READ_WRITE
  * TRANSACTIONAL
  * 
### Persistence Context

Both the org.hibernate.Session API and javax.persistence.EntityManager API represent a context for dealing with persistent data. This concept is called a persistence context. Persistent data has a state in relation to both a persistence context and the underlying database.
* Entity states
  * _new_, or _transient_ - the entity has just been instantiated and is not associated with a persistence context. It has no persistent representation in the database and no identifier value has been assigned.
  * _managed_, or _persistent_ - the entity has an associated identifier and is associated with a persistence context.
  * _detached_ - the entity has an associated identifier but is no longer associated with a persistence context (usually because the persistence context was closed or the instance was evicted from the context)
  * _removed_ - the entity has an associated identifier and is associated with a persistence context, however it is scheduled for removal from the database.