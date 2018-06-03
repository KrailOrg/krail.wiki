
# Change Log for krail


# [0.16.11.0](https://github.com/davidsowerby/krail/tree/) (2018-06-03)

## Summary

- Fix [698](https://github.com/KrailOrg/krail/issues/698) Vaadin to 8.4.2


## Issues closed

### Tasks
- [698](https://github.com/KrailOrg/krail/issues/698) com.vaadin:vaadin-server 8.4.1
 


## Detail

Fix [698](https://github.com/KrailOrg/krail/issues/698) Vaadin to 8.4.2


---
---

# [0.16.10.0](https://github.com/davidsowerby/krail/tree/0.16.10.0) (2018-06-02)

## Summary

- Fix [693](https://github.com/KrailOrg/krail/issues/693) `UIKey` uses UUID instead of sequential count from `UIKeyProvider`.  `UIKeyProvider` removed as now redundant
- Fix [691](https://github.com/KrailOrg/krail/issues/691) PageLoading and PageReady messages added.  Sent via MessageBus


## Issues closed

### Quality
- [693](https://github.com/KrailOrg/krail/issues/693) UIKey needs a better method for incrementing
 

### Enhancements
- [691](https://github.com/KrailOrg/krail/issues/691) Signal "Application Ready"
 


## Detail

Fix [693](https://github.com/KrailOrg/krail/issues/693) `UIKey` uses UUID instead of sequential count from `UIKeyProvider`.  `UIKeyProvider` removed as now redundant


---

Fix [691](https://github.com/KrailOrg/krail/issues/691) PageLoading and PageReady messages added.  Sent via MessageBus


---
---

# [0.16.9.0](https://github.com/davidsowerby/krail/tree/0.16.9.0) (2018-05-31)

## Summary

- Update krail-config to fix push failure
- Devguide amendments


## Issues closed
   None

## Detail

Update krail-config to fix push failure


---

Devguide amendments


---
---

# [0.16.8.0](https://github.com/davidsowerby/krail/tree/0.16.8.0) (2018-05-30)

## Summary

- KrailPushConfiguration added to ScopedUI.  Developer guide amendments.  EasyBinder replaced (but only partially as yet) with integration of native Vaadin bindings
- Developer guide amendments


## Issues closed
   None

## Detail

KrailPushConfiguration added to ScopedUI.  Developer guide amendments.  EasyBinder replaced (but only partially as yet) with integration of native Vaadin bindings


---

Developer guide amendments


---
---

# [0.16.7.0](https://github.com/davidsowerby/krail/tree/0.16.7.0) (2018-05-18)

## Summary

- Fix [700](https://github.com/KrailOrg/krail/issues/700) Push configuration modified for Vertx.  New package uk.q3c.core.env


## Issues closed

### Tasks
- [700](https://github.com/KrailOrg/krail/issues/700) PushConfiguration for Vertx
 


## Detail

Fix [700](https://github.com/KrailOrg/krail/issues/700) Push configuration modified for Vertx.  New package uk.q3c.core.env


---
---

# [0.16.6.0](https://github.com/davidsowerby/krail/tree/0.16.6.0) (2018-05-14)

## Summary

- Fix [699](https://github.com/KrailOrg/krail/issues/699) Made I18NProcessor and VaadinNotification Serializable
- KrailVerticle becomes SessionInitListener, see [671](https://github.com/KrailOrg/krail/issues/671)
- VertxInjectorLocator creates Injector on demand


## Issues closed

### Fixes
- [699](https://github.com/KrailOrg/krail/issues/699) DefaultI18NProcessor NotSerializable
 


## Detail

Fix [699](https://github.com/KrailOrg/krail/issues/699) Made I18NProcessor and VaadinNotification Serializable


---

KrailVerticle becomes SessionInitListener, see [671](https://github.com/KrailOrg/krail/issues/671)


---

VertxInjectorLocator creates Injector on demand


---
---

# [0.16.5.1](https://github.com/davidsowerby/krail/tree/0.16.5.1) (2018-05-13)

## Summary

- Fixed compile error in test
- Serialization fixes.  SimpleContext moved to test folder
- transfer
- Glossary added
- Documentation corrections
- Fix [696](https://github.com/KrailOrg/krail/issues/696) Amended Tutorial - Options


## Issues closed

### Documentation
- [696](https://github.com/KrailOrg/krail/issues/696) Typo in tutorial-options
 


## Detail

Fixed compile error in test


---

Serialization fixes.  SimpleContext moved to test folder


---

transfer


---

Glossary added


---

Documentation corrections


---

Fix [696](https://github.com/KrailOrg/krail/issues/696) Amended Tutorial - Options


---
---

# [0.16.4.3](https://github.com/davidsowerby/krail/tree/0.16.4.3) (2018-05-10)

## Summary

- Updated Readme and Release notes
- Dev guide corrections of links and formatting
- Typo correction
- User Guide checked for format and linking errors
- Fix [695](https://github.com/KrailOrg/krail/issues/695) Documentation converted to rst and re-imported to ReadTheDocs
- Removed old document control files
- Title added
- Tutorial migrated to RST
- Dev guide and User guide files converted to RST.  Document structure organised.  The files will need tidying up - there are some conversion errors.
- Docs to RST
- Merge branch 'doc-rst' of https://github.com/davidsowerby/krail into doc-rst
- Serialization fixes
- User guide converted to RST
- Limited changelog versions to 10


## Issues closed

### Documentation
- [695](https://github.com/KrailOrg/krail/issues/695) Consider migrating documentation back to ReadTheDocs
 


## Detail

Updated Readme and Release notes


---

Dev guide corrections of links and formatting


---

Typo correction


---

User Guide checked for format and linking errors


---

Fix [695](https://github.com/KrailOrg/krail/issues/695) Documentation converted to rst and re-imported to ReadTheDocs


---

Removed old document control files


---

Title added


---

Tutorial migrated to RST


---

Dev guide and User guide files converted to RST.  Document structure organised.  The files will need tidying up - there are some conversion errors.


---

Docs to RST


---

Merge branch 'doc-rst' of https://github.com/davidsowerby/krail into doc-rst


---

Serialization fixes


---

User guide converted to RST


---

Limited changelog versions to 10


---
---

# [0.16.3.0](https://github.com/davidsowerby/krail/tree/0.16.3.0) (2018-04-27)

## Summary

- Update version and release notes
- Fix [690](https://github.com/KrailOrg/krail/issues/690) In UIScope, Guice keys are proxied using GuiceKeyProxy, readObject / writeObject methods introduced
- Kotlin "org.jetbrains.kotlin.jvm" changed to old format to enable use of version variable


## Issues closed

### Fixes
- [690](https://github.com/KrailOrg/krail/issues/690) UIScope Serialization fails if it has content
 


## Detail

Update version and release notes


---

Fix [690](https://github.com/KrailOrg/krail/issues/690) In UIScope, Guice keys are proxied using GuiceKeyProxy, readObject / writeObject methods introduced


---

Kotlin "org.jetbrains.kotlin.jvm" changed to old format to enable use of version variable


---
---

# [0.16.2.0](https://github.com/davidsowerby/krail/tree/0.16.2.0) (2018-04-26)

## Summary

- Updated Kotlin.  Updated q3c-util to bring in GuiceKeyProxy (see #690).  Cleared some compiler warnings


## Issues closed
   None

## Detail

Updated Kotlin.  Updated q3c-util to bring in GuiceKeyProxy (see #690).  Cleared some compiler warnings


---
---
