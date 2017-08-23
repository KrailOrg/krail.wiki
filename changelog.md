
# Change Log for krail


# [0.10.0.0](https://github.com/davidsowerby/krail/tree/0.10.0.0) (2017-08-23)

## Summary

- Enabled release
- Fix [603](https://github.com/davidsowerby/krail/issues/603) KayTee applied.  Release at 0.10.0.0
- Fix [543](https://github.com/davidsowerby/krail/issues/543) net.jodah.typetools removed, no longer used
- Fix [596](https://github.com/davidsowerby/krail/issues/596), Fix [595](https://github.com/davidsowerby/krail/issues/595) Updated test dependencies, cleaned up test layout
- Fix [619](https://github.com/davidsowerby/krail/issues/619) mkdocs.yml had been scrambled by some wayward search and replace
- Fix [600](https://github.com/davidsowerby/krail/issues/600) Vaadin 7.7.10
- Fix [598](https://github.com/davidsowerby/krail/issues/598) Shiro to 1.4.0
- Fix [553](https://github.com/davidsowerby/krail/issues/553) Guice 4.1.0
- Application configuration moved to krail-config.  Current refactoring task now complete
- Renamed VaadinI18NModule to KrailI18NModule to be consistent.  All unit and functional tests green.  I18N and Option refactoring complete
- Corrected another missing binding.  Units tests pass, functional tests have the same failures as at start (see davidsowerby/krail-testApp#18)
- Corrected some missing bindings
- Updated release notes
- I18N and Option are external
- Updated option-api, which now eliminates the need for i18n-persist-api
- Switched to option-api (which now incorporates option-persist-api)
- `OptionContainerProvider` moves to `uk.q3c.krail.option.persist.OptionContainerProvider`
- krail-config-api extracted.  AbstractServiceModule and DependencyDefinition extract to krail-service-api
- krail-service-api extracted.  NamedAndDescribed moved to krail-i18n-api.  eventbus-api extracted
- Package rename 'uk.q3c.krail.core.services' becomes 'uk.q3c.krail.core.service'
- External krail-option-persist-api
- External krail-i18n-persist-api
- OptionKey definitions moved from PatternSourceProvider to DefaultPatternSourceProvider, I18NKeys defined for I18n persist
- External option-api
- External persist-api
- External i18n-api
- VaadinContainerProvider is parameterised.  Moved JPAContainer interfaces back to krail-jpa.
- Moved JPAContainer interfaces in to the core from krail-jpa to remove krail-jpa dependency on Vaadin
- Relocated 'In Memory' and Container related classes
- I18N pacage free of references to Shiro and Vaadin
- I18NModule javadoc change only, references to Vaadin removed.  TestI18NModule redundant PatternSource binding removed
- DefaultClassPatternDao uses OptionContext instead of VaadinOptionContext
- DefaultPatternCacheLoader uses OptionContext instead of VaadinOptionContext
- PatternSourceProvider uses OptionContext instead of VaadinOptionContext
- I18NModule binding of CurrentLocale is to DefaultCurrentLocale.  VaadinI18NModule binds to VaadinCurrentLocale
- Binding methods in I18NModule overridden in `VaadinI18NModule` to use Vaadin related scopes
- `OptionSource` and `DefaultOptionSource` have getContainer() method moved to `VaadinOptionSource` and `DefaultOptionSource`, to remove dependency on Vaadin
- OptionContext changed to remove dependency on Vaadin
- Javadoc incorrect but also create import on Vaadin
- Scope binding removed from OptionCache binding, removes dependency on Vaadin
- SimpleUserHierarchy replaced with DefaultUserHierarchy to decouple Option from Shiro
- - There were some annotations with names beginning with '@Default', which can cause a name clash, as most implementations are 'Defaultxxx'.  The following annotations changed:
- PermissionVerifier introduced to help decouple Option from Shiro
- First cut at relocating Option
- PersistenceConfigurationException added
- MockTranslate improved.  VaadinI18NModule added. DefaultTranslate implements "strictness" from MessageFormat2
- uk.q3c.krail.core.testutil.option and uk.q3c.krail.core.testutil.i18n moved to uk.q3c.krail.option.test and uk.q3c.krail.i18n.test
- Scope of `DefaultOptionCache` is set in `OptionModule` instead of by annotation
- KrailPersistenceUnitHelper split into I18NPersistenceHelper and OptionPersistenceHelper
- KrailPersistenceUnit split into I18NPersistenceEnabler and OptionPersistenceEnabler
- Re-arranged i18n to accommodate persistence structure
- Moved I18n to proposed new location. BusMessage moved out to **eventbus-api**
- Refactoring uk.q3c.krail.core.data, most moved to uk.q3c.krail.persist
- Config package restructured
- Utility classes moved to q3c-util
- Updated Readme
- @Nonnull and @Nullable removed from all.  These are not applied consistently enough to be reliable, and the IDE can often generate different test results (from Gradle) by applying runtime assertions on these annotations
- Deleted coveralls and travis files
- Updated gitignore to exclude all IDEA project files


## Issues closed

### Fixes
- [619](https://github.com/davidsowerby/krail/issues/619) ReadTheDocs failed
 

### Tasks
- [543](https://github.com/davidsowerby/krail/issues/543) net.jodah:typetools 0.4.5
- [553](https://github.com/davidsowerby/krail/issues/553) com.google.inject:guice 4.1.0
- [595](https://github.com/davidsowerby/krail/issues/595) org.spockframework:spock-core 1.1-groovy-2.4
- [596](https://github.com/davidsowerby/krail/issues/596) org.assertj:assertj-core 3.7.0
- [598](https://github.com/davidsowerby/krail/issues/598) org.apache.shiro:shiro-all 1.4.0
- [600](https://github.com/davidsowerby/krail/issues/600)  com.vaadin:vaadin-server 7.7.10
 

### Documentation
- [619](https://github.com/davidsowerby/krail/issues/619) ReadTheDocs failed
 


## Detail

Enabled release


---

Fix [603](https://github.com/davidsowerby/krail/issues/603) KayTee applied.  Release at 0.10.0.0


---

Fix [543](https://github.com/davidsowerby/krail/issues/543) net.jodah.typetools removed, no longer used


---

Fix [596](https://github.com/davidsowerby/krail/issues/596), Fix [595](https://github.com/davidsowerby/krail/issues/595) Updated test dependencies, cleaned up test layout

All testCompile dependencies updated to latest versions
Unnecessary use of compile for test dependencies removed, Spock still needed for OptionDaoTestBase (which is used externally, hence in src branch)


---

Fix [619](https://github.com/davidsowerby/krail/issues/619) mkdocs.yml had been scrambled by some wayward search and replace


---

Fix [600](https://github.com/davidsowerby/krail/issues/600) Vaadin 7.7.10


---

Fix [598](https://github.com/davidsowerby/krail/issues/598) Shiro to 1.4.0


---

Fix [553](https://github.com/davidsowerby/krail/issues/553) Guice 4.1.0

Required later version of commons-beanutils
TestKrailI18NModule+ moved to java folder - not visible to all tests when in Groovy folder


---

Application configuration moved to krail-config.  Current refactoring task now complete

EventBus and Service packages will be reviewed when we consider Eclipse Vert.x, as either could end up being replaced


---

Renamed VaadinI18NModule to KrailI18NModule to be consistent.  All unit and functional tests green.  I18N and Option refactoring complete


---

Corrected another missing binding.  Units tests pass, functional tests have the same failures as at start (see davidsowerby/krail-testApp#18)


---

Corrected some missing bindings


---

Updated release notes


---

I18N and Option are external


---

Updated option-api, which now eliminates the need for i18n-persist-api


---

Switched to option-api (which now incorporates option-persist-api)


---

`OptionContainerProvider` moves to `uk.q3c.krail.option.persist.OptionContainerProvider`


---

krail-config-api extracted.  AbstractServiceModule and DependencyDefinition extract to krail-service-api


---

krail-service-api extracted.  NamedAndDescribed moved to krail-i18n-api.  eventbus-api extracted


---

Package rename 'uk.q3c.krail.core.services' becomes 'uk.q3c.krail.core.service'


---

External krail-option-persist-api


---

External krail-i18n-persist-api


---

OptionKey definitions moved from PatternSourceProvider to DefaultPatternSourceProvider, I18NKeys defined for I18n persist


---

External option-api


---

External persist-api


---

External i18n-api


---

VaadinContainerProvider is parameterised.  Moved JPAContainer interfaces back to krail-jpa.


---

Moved JPAContainer interfaces in to the core from krail-jpa to remove krail-jpa dependency on Vaadin


---

Relocated 'In Memory' and Container related classes

All Container related classes remain in the core, as they relate only to Vaadin (though they will become redundant under Vaadin 8)
All classes relating to the provision of In Memory "persistence", are within **option** and **option-api**, primarily for use in testing


---

I18N pacage free of references to Shiro and Vaadin


---

I18NModule javadoc change only, references to Vaadin removed.  TestI18NModule redundant PatternSource binding removed


---

DefaultClassPatternDao uses OptionContext instead of VaadinOptionContext


---

DefaultPatternCacheLoader uses OptionContext instead of VaadinOptionContext


---

PatternSourceProvider uses OptionContext instead of VaadinOptionContext


---

I18NModule binding of CurrentLocale is to DefaultCurrentLocale.  VaadinI18NModule binds to VaadinCurrentLocale


---

Binding methods in I18NModule overridden in `VaadinI18NModule` to use Vaadin related scopes


---

`OptionSource` and `DefaultOptionSource` have getContainer() method moved to `VaadinOptionSource` and `DefaultOptionSource`, to remove dependency on Vaadin


---

OptionContext changed to remove dependency on Vaadin

- `OptionContext.getOption()` changed to `OptionContext.optionInstance()`
- `OptionContext` is parameterised to enable response to different change event types.
- `VaadinOptionContext` extends `OptionContext` and replaces most existing uses of `OptionContext`


---

Javadoc incorrect but also create import on Vaadin


---

Scope binding removed from OptionCache binding, removes dependency on Vaadin


---

SimpleUserHierarchy replaced with DefaultUserHierarchy to decouple Option from Shiro


---

- There were some annotations with names beginning with '@Default', which can cause a name clash, as most implementations are 'Defaultxxx'.  The following annotations changed:
    - `@DefaultUserHierarchy` renamed to  `@UserHierarchyDefault`
    - `@DefaultActiveOptionSource` renamed to `@ActiveOptionSourceDefault`
    - `@DefaultLocale` renamed to `@LocaleDefault`


---

PermissionVerifier introduced to help decouple Option from Shiro


---

First cut at relocating Option


---

PersistenceConfigurationException added


---

MockTranslate improved.  VaadinI18NModule added. DefaultTranslate implements "strictness" from MessageFormat2


---

uk.q3c.krail.core.testutil.option and uk.q3c.krail.core.testutil.i18n moved to uk.q3c.krail.option.test and uk.q3c.krail.i18n.test


---

Scope of `DefaultOptionCache` is set in `OptionModule` instead of by annotation


---

KrailPersistenceUnitHelper split into I18NPersistenceHelper and OptionPersistenceHelper


---

KrailPersistenceUnit split into I18NPersistenceEnabler and OptionPersistenceEnabler


---

Re-arranged i18n to accommodate persistence structure


---

Moved I18n to proposed new location. BusMessage moved out to **eventbus-api**


---

Refactoring uk.q3c.krail.core.data, most moved to uk.q3c.krail.persist


---

Config package restructured


---

Utility classes moved to q3c-util


---

Updated Readme


---

@Nonnull and @Nullable removed from all.  These are not applied consistently enough to be reliable, and the IDE can often generate different test results (from Gradle) by applying runtime assertions on these annotations


---

Deleted coveralls and travis files


---

Updated gitignore to exclude all IDEA project files


---
---

# [0.9.9](https://github.com/davidsowerby/krail/tree/0.9.9) (2016-02-18)

## Summary

- Released at version 0.9.9
- Fix [539](https://github.com/davidsowerby/krail/issues/539) Vaadin 7.6.3
- Fix [537](https://github.com/davidsowerby/krail/issues/537) Gradle needs groovy files in groovy folder
- Fix [536](https://github.com/davidsowerby/krail/issues/536) Tutorial reference to Vaadin Push notes
- See [535](https://github.com/davidsowerby/krail/issues/535) Test amendment
- Fix [535](https://github.com/davidsowerby/krail/issues/535) Call to Broadcaster.broadcast with component
- Fix [534](https://github.com/davidsowerby/krail/issues/534) Translation test failures
- Fix [533](https://github.com/davidsowerby/krail/issues/533) Logging for push
- Fix [524](https://github.com/davidsowerby/krail/issues/524) Tutorial updates
- See [524](https://github.com/davidsowerby/krail/issues/524) Tutorial updates
- Fix [532](https://github.com/davidsowerby/krail/issues/532) ViewBase getTranslate() added
- Fix [530](https://github.com/davidsowerby/krail/issues/530) ConfigurationModuleBase addConfig() made public
- Fix [526](https://github.com/davidsowerby/krail/issues/526) Test base and helpers moved to testUtil
- Fix [525](https://github.com/davidsowerby/krail/issues/525) Removed UnitTestFor annotation
- Readme date
- See [513](https://github.com/davidsowerby/krail/issues/513) Badges added
- See [513](https://github.com/davidsowerby/krail/issues/513) Separation from master
- See [513](https://github.com/davidsowerby/krail/issues/513) .travis.yml
- See [513](https://github.com/davidsowerby/krail/issues/513) Move Spock tests
- Fix [522](https://github.com/davidsowerby/krail/issues/522) Gitter badge added


## Issues closed

### Fixes
- [530](https://github.com/davidsowerby/krail/issues/530) ConfigurationModuleBase.addConfig() needs to be public
- [532](https://github.com/davidsowerby/krail/issues/532) Translate must be visible in ViewBase sub-classes
- [534](https://github.com/davidsowerby/krail/issues/534) Translation tests failing
 

### Quality
- [534](https://github.com/davidsowerby/krail/issues/534) Translation tests failing
 

### Tasks
- [522](https://github.com/davidsowerby/krail/issues/522) Gitter tag on README
- [524](https://github.com/davidsowerby/krail/issues/524) Check Tutorial
- [526](https://github.com/davidsowerby/krail/issues/526) Move test base and helpers to enable JPA separation
- [533](https://github.com/davidsowerby/krail/issues/533) Improve logging for push
- [535](https://github.com/davidsowerby/krail/issues/535) Broadcaster.broadcast() needs to be easier to call
- [539](https://github.com/davidsowerby/krail/issues/539) Vaadin 7.6.3
 

### Documentation
- [524](https://github.com/davidsowerby/krail/issues/524) Check Tutorial
- [536](https://github.com/davidsowerby/krail/issues/536) Tutorial should reference push config info in Vaadin documentation
 


## Detail

Released at version 0.9.9

---

Fix [539](https://github.com/davidsowerby/krail/issues/539) Vaadin 7.6.3


---

Fix [537](https://github.com/davidsowerby/krail/issues/537) Gradle needs groovy files in groovy folder


---

Fix [536](https://github.com/davidsowerby/krail/issues/536) Tutorial reference to Vaadin Push notes


---

See [535](https://github.com/davidsowerby/krail/issues/535) Test amendment

Should have been with previous commit


---

Fix [535](https://github.com/davidsowerby/krail/issues/535) Call to Broadcaster.broadcast with component

A bit more logging added in PushMessageRouter


---

Fix [534](https://github.com/davidsowerby/krail/issues/534) Translation test failures

TestLabelKey had been moved to testUtil, but its associated translations had not


---

Fix [533](https://github.com/davidsowerby/krail/issues/533) Logging for push

Removed clear text messages from logging, replaced with UIKey (sender) identifier and message id


---

Fix [524](https://github.com/davidsowerby/krail/issues/524) Tutorial updates

Updates to krail 0.9.9, for sections 1-12 inclusive


---

See [524](https://github.com/davidsowerby/krail/issues/524) Tutorial updates

Updates to krail 0.9.9, for sections 1-9 inclusive


---

Fix [532](https://github.com/davidsowerby/krail/issues/532) ViewBase getTranslate() added


---

Fix [530](https://github.com/davidsowerby/krail/issues/530) ConfigurationModuleBase addConfig() made public


---

Fix [526](https://github.com/davidsowerby/krail/issues/526) Test base and helpers moved to testUtil

Also refactored packages to mirror the core structure


---

Fix [525](https://github.com/davidsowerby/krail/issues/525) Removed UnitTestFor annotation

Not used consistently, serves no real purpose


---

Readme date


---

See [513](https://github.com/davidsowerby/krail/issues/513) Badges added

Travis and Coveralls badges added.  Item 8 complete


---

See [513](https://github.com/davidsowerby/krail/issues/513) Separation from master

Items 1, 2 & 3 completed


---

See [513](https://github.com/davidsowerby/krail/issues/513) .travis.yml

Items 4 & 5 done (should not actually copy coveralls.yml, the key is different)


---

See [513](https://github.com/davidsowerby/krail/issues/513) Move Spock tests

Item 6 complete, all Spock tests in the src/test/groovy folder


---

Fix [522](https://github.com/davidsowerby/krail/issues/522) Gitter badge added

Also added licence as badge


---
---

# [0.9.8](https://github.com/davidsowerby/krail/tree/0.9.8) (2016-02-13)

## Summary

- Released at version 0.9.8
- Release notes and version.properties generated
- Version files updated
- Fix [521](https://github.com/davidsowerby/krail/issues/521) Improve NavigationState
- See [500](https://github.com/davidsowerby/krail/issues/500) code coverage 90%
- Fix [520](https://github.com/davidsowerby/krail/issues/520) Merged ViewBase18N into ViewBase
- See [500](https://github.com/davidsowerby/krail/issues/500), code coverage 88%
- Code coverage 87%
- Code coverage 86%
- Fix [514](https://github.com/davidsowerby/krail/issues/514) Vaadin 7.6.2
- Fix [517](https://github.com/davidsowerby/krail/issues/517) Tests corrected
- [15](https://github.com/davidsowerby/q3c-testUtil/issues/15) separated q3c-testUtil from master build
- Fix [515](https://github.com/davidsowerby/krail/issues/515) injector made package visible
- [513](https://github.com/davidsowerby/krail/issues/513) backed out of separation from master
- [513](https://github.com/davidsowerby/krail/issues/513) adding coverage via coveralls
- [513](https://github.com/davidsowerby/krail/issues/513) handling I18NKey - Enum conversions
- [513](https://github.com/davidsowerby/krail/issues/513) specify java 8
- [513](https://github.com/davidsowerby/krail/issues/513) Build fails with gradlew
- [513](https://github.com/davidsowerby/krail/issues/513) Separated krail core from master project
- [513](https://github.com/davidsowerby/krail/issues/513) travis.yml missed the '.' prefix
- [513](https://github.com/davidsowerby/krail/issues/513) travis.yml added
- [36](https://github.com/davidsowerby/krail-master/issues/36) rename build file
- Fix [499](https://github.com/davidsowerby/krail/issues/499) krail-testUtil merged back into core
- Fix [400](https://github.com/davidsowerby/krail/issues/400) Navigation components aware of excluded nodes
- Fix [502](https://github.com/davidsowerby/krail/issues/502) exceptionToThrow removed from ShiroMethodInterceptor
- Fix [512](https://github.com/davidsowerby/krail/issues/512) OptionKey is immutable
- Fix [509](https://github.com/davidsowerby/krail/issues/509) Reduced duplication of Option handling
- Fix [503](https://github.com/davidsowerby/krail/issues/503) AnnotationOptionList and OptionList inlcuded in conversion
- Fix [511](https://github.com/davidsowerby/krail/issues/511) Option.set parameter order
- Fix [497](https://github.com/davidsowerby/krail/issues/497) Acknowledge FindBugs
- Fix [342](https://github.com/davidsowerby/krail/issues/342) Multi-user testing
- Fix [460](https://github.com/davidsowerby/krail/issues/460) Incorrect InMemory mapping
- Fix [510](https://github.com/davidsowerby/krail/issues/510) DefaultOptionCache is VaadinSessionScoped
- Fix [508](https://github.com/davidsowerby/krail/issues/508) restructured packages
- Fix [507](https://github.com/davidsowerby/krail/issues/507) OptionCacheKey is generic
- Javadoc and documentation
- [500](https://github.com/davidsowerby/krail/issues/500) Code coverage 83%
- Fix [501](https://github.com/davidsowerby/krail/issues/501) Removed field injection from ShiroMethodInterceptor
- Pattern and Option Dao re-structure
- See [340](https://github.com/davidsowerby/krail/issues/340)  FindBugs analysis complete
- Fix [417](https://github.com/davidsowerby/krail/issues/417) ApplicationConfiguration as an interface
- Fix [416](https://github.com/davidsowerby/krail/issues/416) Fluent addConfig() added
- Fix [415](https://github.com/davidsowerby/krail/issues/415) Config layers priority the same as Option
- Fix [496](https://github.com/davidsowerby/krail/issues/496) Vaadin 7.6.1
- Fix [244](https://github.com/davidsowerby/krail/issues/244) Singleton Thread safety
- See [244](https://github.com/davidsowerby/krail/issues/244).  MasterSitemap thread safety
- Fix [236](https://github.com/davidsowerby/krail/issues/236) Replaced static utilities
- Fix [89](https://github.com/davidsowerby/krail/issues/89) LoginView Submit button is default
- Fix [85](https://github.com/davidsowerby/krail/issues/85) Shiro cache added
- Fix [492](https://github.com/davidsowerby/krail/issues/492) Vaadin 7.6.0
- Fix [494](https://github.com/davidsowerby/krail/issues/494) net.jodah update
- Fix [493](https://github.com/davidsowerby/krail/issues/493) update org.reflections to 0.9.10
- Amended README.  Tutorial 'latest' not building, yet master does


## Issues closed

### Fixes
- [342](https://github.com/davidsowerby/krail/issues/342) Scope differences incorrectly handled, Navigator and UserStatus
- [400](https://github.com/davidsowerby/krail/issues/400) Navigation components, confused when parent has all children hidden
- [459](https://github.com/davidsowerby/krail/issues/459) DefaultOptionPopup not converting data types
- [460](https://github.com/davidsowerby/krail/issues/460) Field mapping for In Memory OptionEntity incorrect
- [503](https://github.com/davidsowerby/krail/issues/503) OptionList and AnnotationOptionList missing from DefaultOptionStringConverter.convertStringToValue
- [515](https://github.com/davidsowerby/krail/issues/515) Cannot test "destroy context with null injector"
- [517](https://github.com/davidsowerby/krail/issues/517) DefaultClassPatternDao test fails
 

### Quality
- [501](https://github.com/davidsowerby/krail/issues/501) ShiroMethodInterceptor using field injection
- [515](https://github.com/davidsowerby/krail/issues/515) Cannot test "destroy context with null injector"
- [517](https://github.com/davidsowerby/krail/issues/517) DefaultClassPatternDao test fails
 

### Enhancements
- [415](https://github.com/davidsowerby/krail/issues/415) ApplicationConfiguration override opposite order to Option
- [416](https://github.com/davidsowerby/krail/issues/416) ApplicationConfiguration fluent interface to addConfig
- [417](https://github.com/davidsowerby/krail/issues/417) ApplicationConfiguration should be an interface
- [501](https://github.com/davidsowerby/krail/issues/501) ShiroMethodInterceptor using field injection
- [89](https://github.com/davidsowerby/krail/issues/89) login default button
 

### Tasks
- [236](https://github.com/davidsowerby/krail/issues/236) Should ResourceUtils be singleton?
- [244](https://github.com/davidsowerby/krail/issues/244) Check Singletons
- [492](https://github.com/davidsowerby/krail/issues/492) Vaadin 7.6.0
- [493](https://github.com/davidsowerby/krail/issues/493) org.reflections 0.9.10
- [494](https://github.com/davidsowerby/krail/issues/494) net.jodah:typetools 0.4.3
- [496](https://github.com/davidsowerby/krail/issues/496) Vaadin 7.6.1
- [497](https://github.com/davidsowerby/krail/issues/497) Acknowledge FindBugs
- [499](https://github.com/davidsowerby/krail/issues/499) benefit in separate testUtil module?
- [502](https://github.com/davidsowerby/krail/issues/502) Review use of exceptionToThrow in ShiroMethodInterceptor
- [507](https://github.com/davidsowerby/krail/issues/507) Make OptionCacheKey generic
- [508](https://github.com/davidsowerby/krail/issues/508) Restructure packages
- [509](https://github.com/davidsowerby/krail/issues/509) Reduce duplication in Option handling
- [510](https://github.com/davidsowerby/krail/issues/510) Restrict OptionCache to VaadinSessionScoped?
- [511](https://github.com/davidsowerby/krail/issues/511) Option.set method parameters reversed
- [512](https://github.com/davidsowerby/krail/issues/512) OptionKey should be immutable
- [514](https://github.com/davidsowerby/krail/issues/514) Vaadin 7.6.2
- [520](https://github.com/davidsowerby/krail/issues/520) Merge ViewBaseI18N into ViewBase
- [521](https://github.com/davidsowerby/krail/issues/521) Improve NavigationState
- [85](https://github.com/davidsowerby/krail/issues/85) Enable Shiro caching
 

### Documentation
- [497](https://github.com/davidsowerby/krail/issues/497) Acknowledge FindBugs
 


## Detail

Released at version 0.9.8

---

Release notes and version.properties generated


---

Version files updated


---

Fix [521](https://github.com/davidsowerby/krail/issues/521) Improve NavigationState

Addressed consistency, exception thrown if content accessed and state is inconsistent
Deprecated non-fluent setters
Logic for correct interpretation of URI structure still resides in URIFragmentHandler, so that can be implemented differently if a developer so requires


---

See [500](https://github.com/davidsowerby/krail/issues/500) code coverage 90%


---

Fix [520](https://github.com/davidsowerby/krail/issues/520) Merged ViewBase18N into ViewBase

Added interface NamedAndDescribed with name and description I18NKeys.  KrailView and Service extend this interface and ViewBase / AbstractService provide the translation.
This means that all views are now constructed with a Translate parameter
ScopedUI makes use of this to add view name to the page title
MockTranslate added to simplify testing with I18N


---

See [500](https://github.com/davidsowerby/krail/issues/500), code coverage 88%


---

Code coverage 87%


---

Code coverage 86%

Fix [459](https://github.com/davidsowerby/krail/issues/459) Data conversion for OptionPopup

Data conversion had been omitted, so was only working when the option value type and field value type were the same.  Corrected using Vaadin's DefaultConverterFactory, but expect that to be changed again under [518](https://github.com/davidsowerby/krail/issues/518).


---

Fix [514](https://github.com/davidsowerby/krail/issues/514) Vaadin 7.6.2


---

Fix [517](https://github.com/davidsowerby/krail/issues/517) Tests corrected

Needed   patternCacheKey.getKeyAsEnum() resolving from mock


---

[15](https://github.com/davidsowerby/q3c-testUtil/issues/15) separated q3c-testUtil from master build


---

Fix [515](https://github.com/davidsowerby/krail/issues/515) injector made package visible

 Enables testing of null injector
 Gradle wrapper files re-instated


---

[513](https://github.com/davidsowerby/krail/issues/513) backed out of separation from master

Deferring 513 until later, reverting to centralised build under 'master'


---

[513](https://github.com/davidsowerby/krail/issues/513) adding coverage via coveralls


---

[513](https://github.com/davidsowerby/krail/issues/513) handling I18NKey - Enum conversions

Only casues a problem with Travis build


---

[513](https://github.com/davidsowerby/krail/issues/513) specify java 8


---

[513](https://github.com/davidsowerby/krail/issues/513) Build fails with gradlew

Despite being committed, Travis reports: "Could not find or load main class org.gradle.wrapper.GradleWrapperMain"


---

[513](https://github.com/davidsowerby/krail/issues/513) Separated krail core from master project


---

[513](https://github.com/davidsowerby/krail/issues/513) travis.yml missed the '.' prefix


---

[513](https://github.com/davidsowerby/krail/issues/513) travis.yml added

Ticket cannot be closed until Travis build successful


---

[36](https://github.com/davidsowerby/krail-master/issues/36) rename build file

reverted to 'build.gradle' to enable Travis


---

Fix [499](https://github.com/davidsowerby/krail/issues/499) krail-testUtil merged back into core


---

Fix [400](https://github.com/davidsowerby/krail/issues/400) Navigation components aware of excluded nodes

TreeCopy calls on NodeModifier for implementation specific responses for a node with no children (a 'leaf'), but also adds an 'override' so that TreeCopy can enforce a limited depth copy.
Net result is that navigation components correctly display regardless of whether nodes are excluded or not
Some unused classes deleted


---

Fix [502](https://github.com/davidsowerby/krail/issues/502) exceptionToThrow removed from ShiroMethodInterceptor

There was no value to the previous arrangement
Also corrected SourcePanel - missed from previous commit


---

Fix [512](https://github.com/davidsowerby/krail/issues/512) OptionKey is immutable

Only effect is on an experimental page, which can be addressed later


---

Fix [509](https://github.com/davidsowerby/krail/issues/509) Reduced duplication of Option handling

Restructured OptionDao to use a delegate for different persistence providers, currently just InMemory and JPA.  This removes duplicated logic in krail-jpa, and also enables Option tests to be inherited.
OptionStringConverter renamed OptionElementConverter


---

Fix [503](https://github.com/davidsowerby/krail/issues/503) AnnotationOptionList and OptionList inlcuded in conversion

OptionListConverter invoked directly from the OptionDao
renamed OptionStringConverter OptionElementConverter
AnnotationOptionList added to the OptionElementConverter


---

Fix [511](https://github.com/davidsowerby/krail/issues/511) Option.set parameter order

Changed to be in key-value order


---

Fix [497](https://github.com/davidsowerby/krail/issues/497) Acknowledge FindBugs


---

Fix [342](https://github.com/davidsowerby/krail/issues/342) Multi-user testing

Changes are actually in testApp


---

Fix [460](https://github.com/davidsowerby/krail/issues/460) Incorrect InMemory mapping

Completely replaced the unnecessarily complex InMemory store with a much simpler version.

Refactored classes that were missed under [508](https://github.com/davidsowerby/krail/issues/508) - a number of persistence related classes were in core i18n and option packages.


---

Fix [510](https://github.com/davidsowerby/krail/issues/510) DefaultOptionCache is VaadinSessionScoped

 Using annotation instead of binding.  Removed userId from OptionCacheKey


---

Fix [508](https://github.com/davidsowerby/krail/issues/508) restructured packages


---

Fix [507](https://github.com/davidsowerby/krail/issues/507) OptionCacheKey is generic


---

Javadoc and documentation


---

[500](https://github.com/davidsowerby/krail/issues/500) Code coverage 83%

DefaultOptionStringConverter corrected:  LocalDateTime format, recognition of I18NKey and Enum
StackTraceUtil replaced by commons.lang.ExceptionUtil


---

Fix [501](https://github.com/davidsowerby/krail/issues/501) Removed field injection from ShiroMethodInterceptor

Replaced by using providers to avoid the Guice Lifecycle conflict that the field injection was intended to avoid


---

Pattern and Option Dao re-structure

Needed to accommodate restucutruin of Daos, see [18](https://github.com/davidsowerby/krail-jpa/issues/18)


---

See [340](https://github.com/davidsowerby/krail/issues/340)  FindBugs analysis complete


---

Fix [417](https://github.com/davidsowerby/krail/issues/417) ApplicationConfiguration as an interface

Also a few minor code changes from quality review, and improved test coverage


---

Fix [416](https://github.com/davidsowerby/krail/issues/416) Fluent addConfig() added


---

Fix [415](https://github.com/davidsowerby/krail/issues/415) Config layers priority the same as Option

Previously the configuration layers in ApplicationConfiguration were the opposite way round to that used in Option.  Both now have the lowest number as the highest priority


---

Fix [496](https://github.com/davidsowerby/krail/issues/496) Vaadin 7.6.1

Also Guava to 19.0


---

Fix [244](https://github.com/davidsowerby/krail/issues/244) Singleton Thread safety

All Singletons checked for thread safety

Further changes to Services design, partly to overcome deadlocks.  RelatedServicesExecutor is delegate to start/stop dependencies/dependants
The lifecycle is abbreviated with a Cause  added, mainly  for STOPPED and FAILED states


---

See [244](https://github.com/davidsowerby/krail/issues/244).  MasterSitemap thread safety

Introduced SitemapQueue, which is not yet necessary but will help with [254](https://github.com/davidsowerby/krail/issues/254), as it enables the switching of MasterSitemap versions.  A timeout has been added for loading of the MasterSitemap.

MasterSitemap is now locked after initial load, which removes the need for managing concurrent thread access, as it is now read-only once loaded.

A common BusProvider interface has been added

ApplicationConfiguration considered for making Threadsafe.   See [495](https://github.com/davidsowerby/krail/issues/495) for explanation.  Tutorial and Javadoc updated

A number of small changes made as part of quality review


---

Fix [236](https://github.com/davidsowerby/krail/issues/236) Replaced static utilities

ClassNameUtils and ResourceUtils are interfaces with default implementations, enabling replacement by developers.  Bindings are in UtilsModule


---

Fix [89](https://github.com/davidsowerby/krail/issues/89) LoginView Submit button is default

'Enter' submits credentials


---

Fix [85](https://github.com/davidsowerby/krail/issues/85) Shiro cache added

Cache implementation can be changed by overriding DefaultShiroModule.bindCacheManager()


---

Fix [492](https://github.com/davidsowerby/krail/issues/492) Vaadin 7.6.0


---

Fix [494](https://github.com/davidsowerby/krail/issues/494) net.jodah update

net.jodah:typetools:0.4.3


---

Fix [493](https://github.com/davidsowerby/krail/issues/493) update org.reflections to 0.9.10


---

Amended README.  Tutorial 'latest' not building, yet master does


---
---

# [0.9.7](https://github.com/davidsowerby/krail/tree/0.9.7) (2015-12-30)

## Summary

- Released at version 0.9.7
- Release notes and version.properties generated
- Updated version and version description
- Demo removed from the build
- Tutorial is now complete and Dev Guide material migrated
- Fix [491](https://github.com/davidsowerby/krail/issues/491) Dependency parameter 'required' changed to 'optional'
- Fix [395](https://github.com/davidsowerby/krail/pull/395) Manual merge of Eclipse chapter
- Fix [486](https://github.com/davidsowerby/krail/issues/486) Corrected navigation response to invalid URI
- Fix [488](https://github.com/davidsowerby/krail/issues/488) Service with state INITIAL cannot be stopped or failed
- Fix [489](https://github.com/davidsowerby/krail/issues/489) ScopedUI unregisters from Broadcaster
- Fix [490](https://github.com/davidsowerby/krail/issues/490) Push added as part of standard build
- Fix [484](https://github.com/davidsowerby/krail/issues/484) @Dependency in SitemapService replaced
- Fix [485](https://github.com/davidsowerby/krail/issues/485) Use event bus providers
- Corrected Tutorial index
- Tutorial for Vaadin Push completed
- Tutorial file names changed to names instead of numbers
- Services tutorial complete
- EventBus tutorial complete.
- Javadoc updates only
- Fix [482](https://github.com/davidsowerby/krail/issues/482) Vaadin 7.5.10
- Fix [483](https://github.com/davidsowerby/krail/pull/483) Acknowledgements
- Tutorial 11 (Guice scopes) added
- typos in tutorial01
- Fix [480](https://github.com/davidsowerby/krail/issues/480) Using Guice to define Service dependencies
- Fix [478](https://github.com/davidsowerby/krail/issues/478) Vaadin 7.5.9
- Fix [240](https://github.com/davidsowerby/krail/issues/240) Services redesigned
- Fix [477](https://github.com/davidsowerby/krail/issues/477) Vaadin 7.5.8
- Fix [468](https://github.com/davidsowerby/krail/issues/468) Merge AbstractService & AbstractServiceI18N
- Fix [474](https://github.com/davidsowerby/krail/issues/474) Vaadin 7.5.7
- Fix [465](https://github.com/davidsowerby/krail/issues/465) Change to MkDocs index file
- Update README
- Update README


## Issues closed

### Pull Requests
- [395](https://github.com/davidsowerby/krail/pull/395) elipse ide
- [483](https://github.com/davidsowerby/krail/pull/483) Update README.md
 

### Fixes
- [486](https://github.com/davidsowerby/krail/issues/486) Error 500 instead of Invalid URI
- [488](https://github.com/davidsowerby/krail/issues/488) Service INITIAL to STOPPED
- [489](https://github.com/davidsowerby/krail/issues/489) DefaultBroadcaster holds strong UI references
- [490](https://github.com/davidsowerby/krail/issues/490) Push in build file not valid
 

### Enhancements
- [240](https://github.com/davidsowerby/krail/issues/240) Loop detection for @Dependency
- [466](https://github.com/davidsowerby/krail/issues/466) ServicesMonitor to be active
- [473](https://github.com/davidsowerby/krail/issues/473) Remove need for start up logic in specific services
- [491](https://github.com/davidsowerby/krail/issues/491) @Dependency annotation params not consistent
 

### Tasks
- [102](https://github.com/davidsowerby/krail/issues/102) i18N documentation
- [111](https://github.com/davidsowerby/krail/issues/111) Document I18N in tables
- [112](https://github.com/davidsowerby/krail/issues/112) Document I18N in Tutorial
- [168](https://github.com/davidsowerby/krail/issues/168) Re-write tutorial
- [465](https://github.com/davidsowerby/krail/issues/465) MkDocs change format in mkdocs.yml file
- [468](https://github.com/davidsowerby/krail/issues/468) Merge AbstractService & AbstractServiceI18N
- [469](https://github.com/davidsowerby/krail/issues/469) Standardise composite Service.Status and make public
- [474](https://github.com/davidsowerby/krail/issues/474) Vaadin 7.5.7
- [477](https://github.com/davidsowerby/krail/issues/477) Vaadin 7.5.8
- [478](https://github.com/davidsowerby/krail/issues/478) Vaadin 7.5.9
- [480](https://github.com/davidsowerby/krail/issues/480) Use Guice to specify dependencies
- [482](https://github.com/davidsowerby/krail/issues/482) Vaadin 7.5.10
- [484](https://github.com/davidsowerby/krail/issues/484) Remove @Dependency from SitemapService
- [485](https://github.com/davidsowerby/krail/issues/485) DefaultServicesMonitor to use GlobalBusProvider
 

### Documentation
- [102](https://github.com/davidsowerby/krail/issues/102) i18N documentation
- [111](https://github.com/davidsowerby/krail/issues/111) Document I18N in tables
- [112](https://github.com/davidsowerby/krail/issues/112) Document I18N in Tutorial
- [168](https://github.com/davidsowerby/krail/issues/168) Re-write tutorial
- [262](https://github.com/davidsowerby/krail/issues/262) Complete Refining User Navigation
- [320](https://github.com/davidsowerby/krail/issues/320) Example ValidationKeys
- [331](https://github.com/davidsowerby/krail/issues/331) Update Option documentation
- [332](https://github.com/davidsowerby/krail/issues/332) Document user hierarchies
 


## Detail

Released at version 0.9.7

---

Release notes and version.properties generated

---

Updated version and version description


---

Demo removed from the build


---

Tutorial is now complete and Dev Guide material migrated

Close [332](https://github.com/davidsowerby/krail/issues/332)
Close [331](https://github.com/davidsowerby/krail/issues/331)
Close [320](https://github.com/davidsowerby/krail/issues/320)
Close [262](https://github.com/davidsowerby/krail/issues/262)
Close [168](https://github.com/davidsowerby/krail/issues/168)
Close [112](https://github.com/davidsowerby/krail/issues/112)
Close [111](https://github.com/davidsowerby/krail/issues/111)
Close [102](https://github.com/davidsowerby/krail/issues/102)


---

Fix [491](https://github.com/davidsowerby/krail/issues/491) Dependency parameter 'required' changed to 'optional'

Devguide files changed to meaningful names and references corrected


---

Fix [395](https://github.com/davidsowerby/krail/pull/395) Manual merge of Eclipse chapter


---

Fix [486](https://github.com/davidsowerby/krail/issues/486) Corrected navigation response to invalid URI

Handling of invalid URI moved from KrailErrorHandler to InvalidURIHandler injected directly into Navigator.  Binding for  InvalidURIHandler (formerly  InvalidURIExceptionHandler) moved to NavigationModule


---

Fix [488](https://github.com/davidsowerby/krail/issues/488) Service with state INITIAL cannot be stopped or failed

reset() added to Service (changes state from a stopped or failed state to INITIAL)


---

Fix [489](https://github.com/davidsowerby/krail/issues/489) ScopedUI unregisters from Broadcaster

Unregistered before it completes detach()


---

Fix [490](https://github.com/davidsowerby/krail/issues/490) Push added as part of standard build

Plus minor corrections to tutorial.


---

Fix [484](https://github.com/davidsowerby/krail/issues/484) @Dependency in SitemapService replaced

Replaced with Guice-specified dependency, ApplicationConfigurationService no longer injected


---

Fix [485](https://github.com/davidsowerby/krail/issues/485) Use event bus providers

Replaced all cases of @UIBus, @SessionBus and @GlobalBus annotated constructor parameters with UOIBusProvider, SessionBusProvider and GlobalBusProvider


---

Corrected Tutorial index


---

Tutorial for Vaadin Push completed

Corrected file names


---

Tutorial file names changed to names instead of numbers


---

Services tutorial complete


---

EventBus tutorial complete.

Plus minor Tutorial amends


---

Javadoc updates only


---

Fix [482](https://github.com/davidsowerby/krail/issues/482) Vaadin 7.5.10


---

Fix [483](https://github.com/davidsowerby/krail/pull/483) Acknowledgements

Manual merge and update


---

Tutorial 11 (Guice scopes) added


---

typos in tutorial01


---

Fix [480](https://github.com/davidsowerby/krail/issues/480) Using Guice to define Service dependencies

Design reworked again - design of [478](https://github.com/davidsowerby/krail/issues/478) did not work well with using Guice to define dependencies.  Now possible to define dependencies using annotations or Guice or any combination of them.  Service classes are represented using a ServiceKey to avoid problems with class names changing when enhanced by AOP (or any other enhancer).

Global, Session and UI BusProviders remove risk of annotated constructor paramenters being overriden by an event bus of the wrong scope.

ServiceController replaced by ServicesModel.  Although not implemented it would be perfectly possible to change dependencies or dependency types at run time by manipulating the ServiceModel


---

Fix [478](https://github.com/davidsowerby/krail/issues/478) Vaadin 7.5.9


---

Fix [240](https://github.com/davidsowerby/krail/issues/240) Services redesigned

Major rework of Services and the management of dependencies between them.

Fix [473](https://github.com/davidsowerby/krail/issues/473) ```AbstractService``` provides more robust handling of state changes, making sub-classing simpler.
Fix [466](https://github.com/davidsowerby/krail/issues/466) ServicesController added for active intervention (starting / stopping services), while ```ServiceMonitor``` stays passive
Fix [469](https://github.com/davidsowerby/krail/issues/469) Service.State defined in the Service interface, along with helper methods

Configuration of dependencies can still be applied using @Dependency, but requires implementing ```ServiceUsingDependencyAnnotation```
Dependencies can now also be configured through Guice.

The lifecycle now includes transitional states of STARTING and STOPPING.


---

Fix [477](https://github.com/davidsowerby/krail/issues/477) Vaadin 7.5.8


---

Fix [468](https://github.com/davidsowerby/krail/issues/468) Merge AbstractService & AbstractServiceI18N

AbstractService provides I18N name and description
@Dependency requiredAtStart=false behaviour clarified, and tests amended.  This setting makes the dependency optional.
ClassnameUtils renamed ClassNameUtils
ServiceUtils removed- functionality is in ClassNameUtils


---

Fix [474](https://github.com/davidsowerby/krail/issues/474) Vaadin 7.5.7

Upgrade to Vaadin 7.5.7


---

Fix [465](https://github.com/davidsowerby/krail/issues/465) Change to MkDocs index file

MkDocs have updated their file format for mkdocs.yml


---

Update README


---

Update README


---
---

# [0.9.6](https://github.com/davidsowerby/krail/tree/0.9.6) (2015-08-09)

## Summary

- Released at version 0.9.6
- Release notes and version.properties generated
- Pre-release - update version descriptions and version properties
- Tutorial step 09 completed
- Tutorial step 08a verified and updated
- Tutorial step 08 verified and updated
- Tutorial step 07 verified
- Tutorial step 06 verified and updated
- Tutorial step 05 verified and updated
- Tutorial step 04 verified
- Tutorial step 03 verified
- Tutorial step 02 verified
- Tutorial step 01 verified
- Fix [455](https://github.com/davidsowerby/krail/issues/455) Vaadin 7.5.3
- Fix [454](https://github.com/davidsowerby/krail/issues/454) String conversion provided for all core Option data types
- Fix [449](https://github.com/davidsowerby/krail/issues/449) Vaadin 7.5.2
- Fix [452](https://github.com/davidsowerby/krail/issues/452) Shiro 1.2.4
- Fix [450](https://github.com/davidsowerby/krail/issues/450) Pattern and Option defaults
- Fix [447](https://github.com/davidsowerby/krail/issues/447) Tutorial updated
- Fix [448](https://github.com/davidsowerby/krail/issues/448) InMemory option dao available by default
- Fix [446](https://github.com/davidsowerby/krail/issues/446) InMemoryBundleReader and Writer implemented by default
- Fix [444](https://github.com/davidsowerby/krail/issues/444) Removed @Singleton from DefaultOptionSource
- Fix [432](https://github.com/davidsowerby/krail/issues/432) Validation keys added to export
- See [432](https://github.com/davidsowerby/krail/issues/432) Export keys added to PatternUtility
- Fix [439](https://github.com/davidsowerby/krail/issues/439) Vaadin 7.5.1
- Fix [377](https://github.com/davidsowerby/krail/issues/377) Removed FileSitemap
- refactoring krail-jpa
- IDE incorrectly removing "unnecessary" cast.  Using explicit intermediate variable to overcome
- See [14](https://github.com/davidsowerby/krail-jpa/issues/14) Pattern persistence separated from Option
- OptionModule active source set by default
- See [12](https://github.com/davidsowerby/krail-jpa/issues/12)  OptionDao.write returns saved entity
- Separated OptionContainer from Pattern
- Fix [438](https://github.com/davidsowerby/krail/issues/438) OptionPopup scrolls
- OptionView shows active and selected options sources
- CombinedContainerProvider added, enables a single point of selection for Option or Pattern containers.  Use with caution
- InMemoryContainer added.  ContainerType move to krail core from krail-jpa
- VaadinContainerProvider returns DefaultJpaContainerProvider with correct EntityManagerProvider injected
- Dynamic selection of OptionDao  (see #434) and PatternDao (see #435)
- Fix [433](https://github.com/davidsowerby/krail/issues/433) Vaadin 7.5.0
- Tutorial update for use of @CoreDao
- Persistence Integration and JPA  improvements
- Changed Person<Integer,Integer> to Person<Long,Integer>  to use with StandardJPADao
- Tutorial 08a complete
- Javadoc only
- PatternDao binding moved to I18NModule
- Additional debug statements in DefaultI18NFiledScanner, no code changes
- Default PatternDao added
- Tests added, no changes needed
- Tutorial 08a standard components done
- Javadoc only
- Tutorial 08 completed
- Separated InMemoryPatternStrore, Singleton scoped
- Added cleanup() to clearCache() methods for immediacy
- Tutorial 08 additions
- I18N integration improvements
- Fix [429](https://github.com/davidsowerby/krail/issues/429)  Fluent methods in I18NModule
- See [429](https://github.com/davidsowerby/krail/issues/429) I18NModule changes
- Tutorial 08 single language only
- Tutorial 02 - removed creation of Caption, it is not used until Tutorial 08
- Merge remote-tracking branch 'origin/master'
- Tutorial 08 started
- Merge pull request [427](https://github.com/davidsowerby/krail/pull/427) from Odhrean/develop
- Corrections to Tutorial 07
- Update tutorial06.md


## Issues closed

### Fixes
- [438](https://github.com/davidsowerby/krail/issues/438) OptionPopup not scrollable
- [448](https://github.com/davidsowerby/krail/issues/448) OptionDao not valid with zero config
 

### Enhancements
- [377](https://github.com/davidsowerby/krail/issues/377) Remove File based sitemap loader 
- [429](https://github.com/davidsowerby/krail/issues/429) fluent supportedLocale() & defaultLocale() in I18NModule
- [432](https://github.com/davidsowerby/krail/issues/432) Export I18NKeys as part of System Admin 
 

### Tasks
- [430](https://github.com/davidsowerby/krail/issues/430) BundleWriter for Database
- [433](https://github.com/davidsowerby/krail/issues/433) Vaadin 7.5.0
- [439](https://github.com/davidsowerby/krail/issues/439) Vaadin 7.5.1
- [444](https://github.com/davidsowerby/krail/issues/444) DefaultOptionSource - should not need to be a @Singleton
- [446](https://github.com/davidsowerby/krail/issues/446) InMemory "database" reader could be provided
- [447](https://github.com/davidsowerby/krail/issues/447) Explicit Vaadin version fixed
- [449](https://github.com/davidsowerby/krail/issues/449) Vaadin 7.5.2
- [450](https://github.com/davidsowerby/krail/issues/450) Revisit Option and Pattern (persistence) defaults
- [452](https://github.com/davidsowerby/krail/issues/452) Shiro 1.2.4
- [454](https://github.com/davidsowerby/krail/issues/454) Option conversion for all core Option types
- [455](https://github.com/davidsowerby/krail/issues/455) Vaadin 7.5.3
 

### Documentation
- [447](https://github.com/davidsowerby/krail/issues/447) Explicit Vaadin version fixed
 


## Detail

Released at version 0.9.6

---

Release notes and version.properties generated

---

Pre-release - update version descriptions and version properties


---

Tutorial step 09 completed


---

Tutorial step 08a verified and updated


---

Tutorial step 08 verified and updated


---

Tutorial step 07 verified


---

Tutorial step 06 verified and updated


---

Tutorial step 05 verified and updated


---

Tutorial step 04 verified


---

Tutorial step 03 verified


---

Tutorial step 02 verified


---

Tutorial step 01 verified


---

Fix [455](https://github.com/davidsowerby/krail/issues/455) Vaadin 7.5.3


---

Fix [454](https://github.com/davidsowerby/krail/issues/454) String conversion provided for all core Option data types

OptionList and AnnotationOptionList added.  Both retain a predictable order, and with ```DefaultOptionStringConverter``` OptionList will take any element type that is also supported by ```DefaultOptionStringConverter```


---

Fix [449](https://github.com/davidsowerby/krail/issues/449) Vaadin 7.5.2


---

Fix [452](https://github.com/davidsowerby/krail/issues/452) Shiro 1.2.4


---

Fix [450](https://github.com/davidsowerby/krail/issues/450) Pattern and Option defaults

Significant change to the way I18N patterns are managed through to persistence.  PatternDao implementations replace the BundleReader/BundleWriter implementations
Support for properties files as persistence for Krail core dropped, but there is an open issue [451](https://github.com/davidsowerby/krail/issues/451) to provide utility support.
I18NModule now enables simpler selection of I18N pattern sources, and also add targets for use with auto-stub.
PatternSourceProvider added to simplify injection of pattern related Guice configuration
PatternUtility completely re-implemented
Option defaults not changed
Test coverage improved


---

Fix [447](https://github.com/davidsowerby/krail/issues/447) Tutorial updated

No longer need to specify the Vaadin version.
Tutorial intro includes the need for Gradle 2.5, as required by the plugin update


---

Fix [448](https://github.com/davidsowerby/krail/issues/448) InMemory option dao available by default

The ```DefaultBindingManager``` calls InMemoryModule.provideOptionDao() in addPersistenceModules.
GuiceModuleTestBase created for Spock tests


---

Fix [446](https://github.com/davidsowerby/krail/issues/446) InMemoryBundleReader and Writer implemented by default

Developer does not need to provide implementations now.
Tests added, and merged into a single Spock test, coverage improved


---

Fix [444](https://github.com/davidsowerby/krail/issues/444) Removed @Singleton from DefaultOptionSource


---

Fix [432](https://github.com/davidsowerby/krail/issues/432) Validation keys added to export

Validation reworked.  ValidationKey provides a complete set of I18NKey to replace the Apache BVal string based keys, and there is now no need for the developer to provide substitution.
 The translations provided by BVal have been transposed.
 Exporting ValidationKey added to PatternUtility and the Systems Management pages
 The option to include the field name in the validation message has been removed - as this is based on the property name it also requires translation, which is better done outside of the validation process.


---

See [432](https://github.com/davidsowerby/krail/issues/432) Export keys added to PatternUtility

Does not yet include Validation keys, and is still to be added to a Sys Admin page

Fix [430](https://github.com/davidsowerby/krail/issues/430) BundleWriter for Database.  Much of the BundleWriter was actually done earlier

Dev guide - correction to I18N documentation

See [432](https://github.com/davidsowerby/krail/issues/432) Export keys

Export of LabelKey, DescriptionKey and MessageKey made available in @Experimental page in SystemAdminPages.  ValidationKeys still to do
 Translate API extended to include option to disable check for supported locales

See [432](https://github.com/davidsowerby/krail/issues/432) ValidationKey added

Keys defined for all the JSR303 and the 2 additional BVal validation messages.  Translations for en, es,de,it transferred from BVal


---

Fix [439](https://github.com/davidsowerby/krail/issues/439) Vaadin 7.5.1


---

Fix [377](https://github.com/davidsowerby/krail/issues/377) Removed FileSitemap


---

refactoring krail-jpa


---

IDE incorrectly removing "unnecessary" cast.  Using explicit intermediate variable to overcome

Cast had gone missing from ```DatabaseBundleWriterBase```
Javadoc correction to ```Dao```


---

See [14](https://github.com/davidsowerby/krail-jpa/issues/14) Pattern persistence separated from Option

 PatternEntity  renamed PatternEntity_LongInt to reflect that it is only for use with Long id and integer version
 Changed to principle of sub-classing ```DatabaseBundleReaderBase``` and ```DatabaseBundleWriterBase```, so that the sub-classes can be added to the bundle sources in ```18NModule```
 CombinedContainerProvider removed


---

OptionModule active source set by default

to maintain principle of working "out-of-the-box", active source set to InMemory in ```DefaultBindingManager```


---

See [12](https://github.com/davidsowerby/krail-jpa/issues/12)  OptionDao.write returns saved entity


---

Separated OptionContainer from Pattern

Data now loads correctly but issue with Jpa method of storing entity (davidsowerby/krail-jpa#12)


---

Fix [438](https://github.com/davidsowerby/krail/issues/438) OptionPopup scrolls

Used Panel to hold baseLayout


---

OptionView shows active and selected options sources

Renaming to DefaultOptionSource
OptionKey is no longer immutable, but there is a setter only for the default value.  This is useful for setting a common default for groups of options (see ```SourcePanel``` for an example)


---

CombinedContainerProvider added, enables a single point of selection for Option or Pattern containers.  Use with caution


---

InMemoryContainer added.  ContainerType move to krail core from krail-jpa


---

VaadinContainerProvider returns DefaultJpaContainerProvider with correct EntityManagerProvider injected


---

Dynamic selection of OptionDao  (see #434) and PatternDao (see #435)

Both these DAOs now use annotations for InMemory and JPA persistence units - even an unannotated JPA PU actually gets an annotated (@CoreDao)  DAO.

 These allows the implementation used by  Krail core to be changed externally, and dynamically through CoreOptionDaoProvider and CorePatternDaoProvider

 Many of the changes in this commit are a result of  enforcing a more consistent apprach tot he use ofOptional in the Option framework.  All values to and from Option are natively typed.  All values to and from OptionCache, DefaultOptionCacheLoader,  OptionDao are wrapped in Optional.

 Selection of the active Dao (and therefore persistence source) is via the activeDao() methods of the OptionModule and I18NModule


---

Fix [433](https://github.com/davidsowerby/krail/issues/433) Vaadin 7.5.0


---

Tutorial update for use of @CoreDao


---

Persistence Integration and JPA  improvements

Some small changes in Krail core to make Dao structure simpler
Major changes in krail-jpa to provide a single, simplified, transaction-managed generic Dao (```BaseJpaDao```).  krail-jpa also has a simplified API for instance configuration.  This includes removing BlockDao and StatementDao which were not very useful in practice.
Generic Dao can be instantiated for any persistence unit, using annotation identification.
The test-app  adds tests for Dao providers to ensure that bindings are operating correctly

All DAOs now are annotated (for krail core the annotation is @CoreDao).  This makes it possible to configure any future persistence module to provide persistence for Krail core.    All persistence modules should now implement KrailPersistenceModule

  The persistence elements of Option and I18N have been taken out of their respective Guice modules, and placed in a separate InMemoryModule - the latter now represents the equivalent of a persistence module and is therefore readily interchangeable.

  A lot of tests were changed to incorporate TestPersistenceModule (which is just InMemoryModule with some pre-configuration)


---

Changed Person<Integer,Integer> to Person<Long,Integer>  to use with StandardJPADao


---

Tutorial 08a complete


---

Javadoc only


---

PatternDao binding moved to I18NModule

PatternDao binding was in DataModule, but this caused a massive and inappropriate dependency on DataModule


---

Additional debug statements in DefaultI18NFiledScanner, no code changes


---

Default PatternDao added


---

Tests added, no changes needed


---

Tutorial 08a standard components done


---

Javadoc only


---

Tutorial 08 completed


---

Separated InMemoryPatternStrore, Singleton scoped


---

Added cleanup() to clearCache() methods for immediacy


---

Tutorial 08 additions


---

I18N integration improvements

Redundant check for default locale in supported locales removed from DefaultCurrentLocale
Added database bundle reader to I18NModule
Created InMemoryPatternDao
DataModule cleaned up and fluent method added


---

Fix [429](https://github.com/davidsowerby/krail/issues/429)  Fluent methods in I18NModule

All relevant methods now fluent, so this module could now be fully configured without sub-classing.
Also made naming more consistent - the terms 'source' and 'reader' had been mixed up
Some breaking changes because of the renaming


---

See [429](https://github.com/davidsowerby/krail/issues/429) I18NModule changes

Removed the code relating to 'excludeDrillDown' - this was made redundant by [389](https://github.com/davidsowerby/krail/issues/389) but got left behind


---

Tutorial 08 single language only


---

Tutorial 02 - removed creation of Caption, it is not used until Tutorial 08


---

Merge remote-tracking branch 'origin/master'


---

Tutorial 08 started


---

Merge pull request [427](https://github.com/davidsowerby/krail/pull/427) from Odhrean/develop

Update tutorial06.md

---

Corrections to Tutorial 07


---

Update tutorial06.md

Now  "tutorial.completed from krail.ini is unchanged as there is no value for it in moreConfig.ini" makes sense :)

---
---

# [0.9.5](https://github.com/davidsowerby/krail/tree/0.9.5) (2015-06-14)

## Summary

- Released at version 0.9.5
- Release notes and version.properties generated
- Corrects to tests, and remove casts from DefaultApplicationUI
- Updated version information
- Tutorial updates
- Fix [422](https://github.com/davidsowerby/krail/issues/422) NavTree and SplitPanel disappear when NavTree option deselected
- Fix [423](https://github.com/davidsowerby/krail/issues/423) OptionPopup can be re-used
- Fix [411](https://github.com/davidsowerby/krail/issues/411) Login status panel shows correct state
- Fix [419](https://github.com/davidsowerby/krail/issues/419) Javadoc correction
- Tutorial 06 update from review comment
- Tutorial 07 complete
- Fix [424](https://github.com/davidsowerby/krail/issues/424) Vaadin 7.4.8
- Fix [421](https://github.com/davidsowerby/krail/issues/421) Subject and VaadinSession fixed
- Updated acknowledgements in README
- Tutorial 06 showConfig instead of loadConfig
- Tutorial 06 completed
- Tutorial 05 amended
- Merge branch 'master' into develop
- Readme points to docs at 0.9.4
- Tutorial 05 completed (Options)
- Fix [404](https://github.com/davidsowerby/krail/issues/404) Upgrade to Vaadin 7.4.7
- Pointed to develop branch for Tutorial
- Tutorial updates
- Fix [410](https://github.com/davidsowerby/krail/issues/410) SubjectIdentifier handles null principal
- Corrected Tutorial reference


## Issues closed

### Fixes
- [410](https://github.com/davidsowerby/krail/issues/410) NPE from SubjectIdentifier when no subject principal
- [411](https://github.com/davidsowerby/krail/issues/411) Login status panel not correct after logout
- [421](https://github.com/davidsowerby/krail/issues/421) Shiro SecurityUtils.getSubject() mismatch with VaadinSession
- [422](https://github.com/davidsowerby/krail/issues/422) optionNavTreeVisible=false in DefaultApplicationUI doesn't hide panel
- [423](https://github.com/davidsowerby/krail/issues/423) Two optionPopup.popup on single view don't work
 

### Enhancements
- [418](https://github.com/davidsowerby/krail/issues/418) StandardShiroModule improvements
 

### Tasks
- [404](https://github.com/davidsowerby/krail/issues/404) Vaadin 7.4.7
- [424](https://github.com/davidsowerby/krail/issues/424) Vaadin 7.4.8
 

### Documentation
- [419](https://github.com/davidsowerby/krail/issues/419) Option permission javadoc
 


## Detail

Released at version 0.9.5

---

Release notes and version.properties generated

---

Corrects to tests, and remove casts from DefaultApplicationUI


---

Updated version information


---

Tutorial updates


---

Fix [422](https://github.com/davidsowerby/krail/issues/422) NavTree and SplitPanel disappear when NavTree option deselected

The current solution requires the user to manually refresh the browser to activate changes to options.  Issue [426](https://github.com/davidsowerby/krail/issues/426) has been raised to look at making the changes immediate


---

Fix [423](https://github.com/davidsowerby/krail/issues/423) OptionPopup can be re-used

The same OptionPopup instance can be re-used for a different OptionContext


---

Fix [411](https://github.com/davidsowerby/krail/issues/411) Login status panel shows correct state


---

Fix [419](https://github.com/davidsowerby/krail/issues/419) Javadoc correction

Tutorial typos


---

Tutorial 06 update from review comment


---

Tutorial 07 complete


---

Fix [424](https://github.com/davidsowerby/krail/issues/424) Vaadin 7.4.8


---

Fix [421](https://github.com/davidsowerby/krail/issues/421) Subject and VaadinSession fixed

The MethodInterceptor implementations for all the Shiro annotations have been replaced in order to use SubjectProvider.get() instead of SecurityUtils.getSubject().  The ShiroAopModule is no longer used, and is replaced by the KrailShiroAopModule.

SubjectProvider is an interface now, to overcome circular dependencies in Guice

DefaultSubjectProvider now properly manages the relationship between VaadinSession and Subject.

NotAUserException and NotAGuestException added to more clearly identify cause of authorisation failure, if required.  Handlers for both added, and incorproated into KrailErrorHandler.

Fix [418](https://github.com/davidsowerby/krail/issues/418) StandardShiroModule is now DefaultShiroModule, and a fluent bindRealm() added


---

Updated acknowledgements in README


---

Tutorial 06 showConfig instead of loadConfig


---

Tutorial 06 completed


---

Tutorial 05 amended


---

Merge branch 'master' into develop

Conflicts:
	README.md


---

Readme points to docs at 0.9.4

---

Tutorial 05 completed (Options)


---

Fix [404](https://github.com/davidsowerby/krail/issues/404) Upgrade to Vaadin 7.4.7


---

Pointed to develop branch for Tutorial

---

Tutorial updates


---

Fix [410](https://github.com/davidsowerby/krail/issues/410) SubjectIdentifier handles null principal


---

Corrected Tutorial reference

---
---

# [0.9.4](https://github.com/davidsowerby/krail/tree/0.9.4) (2015-06-02)

## Summary

- Released at version 0.9.4
- Release notes and version.properties generated
- Version info updated
- Minor amendments to Tutorial
- Fix [401](https://github.com/davidsowerby/krail/issues/401) OptionPopup completed, with user access control integration
- Javadoc of UserHierarchy
- See [401](https://github.com/davidsowerby/krail/issues/401) Options Popup available
- Tutorial 04 completed - User Notifications
- Fix [363](https://github.com/davidsowerby/krail/issues/363) Push message handling uses Event Bus
- Fix [399](https://github.com/davidsowerby/krail/issues/399) Remove nullkey from Caption et al
- Fix [402](https://github.com/davidsowerby/krail/issues/402) User notifications via Event Bus
- Tutorial 03 completed - UI & Themes
- Tutorial updates
- Fluent init calls for DefaultUIModule
- Tutorial "Pages & Navigation" complete except for workaround for [400](https://github.com/davidsowerby/krail/issues/400)
- Fix [292](https://github.com/davidsowerby/krail/issues/292) Modify page contributions
- See [398](https://github.com/davidsowerby/krail/issues/398) Null handling for sitemap report
- Tutorial and Dev Guide updates
- See [398](https://github.com/davidsowerby/krail/issues/398) Improve site build debugging
- Grid3x3ViewBase added
- Fix [396](https://github.com/davidsowerby/krail/issues/396) BasicForest replaceNode() method
- Added Configuration Section to the Tutorial.  Referenced the Tutorial from the Readme
- Tutorial, second image
- Tutorial - completed "explore basic app"
- Fix [393](https://github.com/davidsowerby/krail/issues/393) NPE on logout
- Tutorial - fixed image
- Tutorial completed the point where the basic application will run.  Includes a workaround for the Vaadin plugin version issue, and copying of themes.
- Merge pull request [392](https://github.com/davidsowerby/krail/pull/392) from Odhrean/patch-1
- Merge pull request [1](https://github.com/davidsowerby/krail/issues/1) from Odhrean/Odhrean-patch-1
- Update tutorial00.md
- Update tutorial00.md
- Tutorial Documentation
- Documentation
- Update tutorial00.md
- Update mkdocs.yml
- Create tutorial00.md
- Delete tutorial00
- Create tutorial00


## Issues closed

### Fixes
- [393](https://github.com/davidsowerby/krail/issues/393) NPE on log out
- [396](https://github.com/davidsowerby/krail/issues/396) BasicForest replaceNode not nesting correctly
- [408](https://github.com/davidsowerby/krail/issues/408) SubjectIdentifier.userId() throws NPE when not logged in?
 

### Enhancements
- [292](https://github.com/davidsowerby/krail/issues/292) Modify page contributions
- [399](https://github.com/davidsowerby/krail/issues/399) Remove default "nullkey" from Caption et al
- [401](https://github.com/davidsowerby/krail/issues/401) Option popup
- [402](https://github.com/davidsowerby/krail/issues/402) User Notifications to use EventBus
 

### Tasks
- [358](https://github.com/davidsowerby/krail/issues/358) DefaultOptionCache.write does not update the cache
- [363](https://github.com/davidsowerby/krail/issues/363) Push handler to use EventBus
- [407](https://github.com/davidsowerby/krail/issues/407) AuthorisationException should be caught
 


## Detail

Released at version 0.9.4

---

Release notes and version.properties generated

---

Version info updated


---

Minor amendments to Tutorial


---

Fix [401](https://github.com/davidsowerby/krail/issues/401) OptionPopup completed, with user access control integration

The OptionPopup reads an OptionContext for OptionKeys, creates an editor for them dynamically, and allows the user to change the option values. DefaultRealm gives permission for a user to modify their own options only.
The popup includes 'restore to default' buttons.  These delete the user level option entry, thus defaulting to next highest ranked entry.
Removed unnecessary calls with UserHierarchy as a parameter.  These are no longer required, as the hierarchy is injected into the Option implementation.
The DefaultRealm also now has an 'admin' user, which can modify any user options.  DefaultOption checks for permission on write and delete.  There is no restriction on reading options.

Fix [407](https://github.com/davidsowerby/krail/issues/407)  An AuthorizationException is now caught and handled via a user notification - although actually the "bug" was caused by throwing the wrong exception in DefaultOption - that has been corrected an now throws an UnauthorizedException.  The DefaultLoginView is modified to throw an exception specifcally for empty username or password, and this has also been added to the DefaultExceptionHandler.

Fix [408](https://github.com/davidsowerby/krail/issues/408)  SubjectIdentifier now returns a "?" when no userId is present


---

Javadoc of UserHierarchy


---

See [401](https://github.com/davidsowerby/krail/issues/401) Options Popup available

OptionPopupWindow provides the user with a way to change their options.  Content is generated by reflection from the OptionConext.  OptionKey is generified, and the default value provided as part of the key.  Fix [358](https://github.com/davidsowerby/krail/issues/358) OptionCache fixed - it was not handling writes correctly.  OptionCacheKey modified to always include the userId as part of that fix.

OptionPopup still to be integrated with User Access Control


---

Tutorial 04 completed - User Notifications


---

Fix [363](https://github.com/davidsowerby/krail/issues/363) Push message handling uses Event Bus

The PushMessageRouter now uses the Event Bus (@UIBus) to despatch messages received from the Broadcaster.  Both are now interfaces, with default implementations


---

Fix [399](https://github.com/davidsowerby/krail/issues/399) Remove nullkey from Caption et al

Removed from all I18NKeys, and values set where required


---

Fix [402](https://github.com/davidsowerby/krail/issues/402) User notifications via Event Bus

Overall functionality is the same, but implementation is now simpler.  There are currently no configuration options however, except to exclude the MessageBar and/or  VaadinNotification from the UI.  Options have been deferred to [403](https://github.com/davidsowerby/krail/issues/403)


---

Tutorial 03 completed - UI & Themes


---

Tutorial updates


---

Fluent init calls for DefaultUIModule

See [374](https://github.com/davidsowerby/krail/issues/374).  Remove the end for sub-classing DefaultUIModule just to set the UI class and application name.  Both can now be done in the Binding Manager by:

 - new DefaultUIModule().applicationTitleKey(key).uiClass(clazz)


---

Tutorial "Pages & Navigation" complete except for workaround for [400](https://github.com/davidsowerby/krail/issues/400)


---

Fix [292](https://github.com/davidsowerby/krail/issues/292) Modify page contributions

DirectSitemapModule has rootURI() method to enable setting the place in the sitemap where the pages should go - this can be configured as part of the construction of the module,  new SystemAdminPages().rootUrl("newurl")


---

See [398](https://github.com/davidsowerby/krail/issues/398) Null handling for sitemap report

Handled nulls for module names and annotation sources


---

Tutorial and Dev Guide updates

Pages for all the currently planned Tutorial pages added.  Tutorial goes as far as adding pages


---

See [398](https://github.com/davidsowerby/krail/issues/398) Improve site build debugging

 Made the Sitemap build report available in log output and in embryonic System Administration pages.  Sitemap loaders now provide more information in the report when the build is successful.  DefaultRealm updated so that these pages are visible once logged in


---

Grid3x3ViewBase added

A convenience KrailView class with a 3x3 grid


---

Fix [396](https://github.com/davidsowerby/krail/issues/396) BasicForest replaceNode() method

The Jung graph that BasicForest is based on ensures that integrity is maintained at all times - the down side to that is it makes it hard to move a node from part of the graph to another, which BasicForest was previously doing incorrectly.  The method now used takes a sub-graph onto the replacement node, and then copies the sub-graph back into the main graph.  This could have some performance issues for a large site, see [397](https://github.com/davidsowerby/krail/issues/397)

SitemapChecker has been renamed, as it does actually makes changes to the MasterSitemap, and the name suggested something entirely passive.  It is now SitemapFinisher


---

Added Configuration Section to the Tutorial.  Referenced the Tutorial from the Readme


---

Tutorial, second image


---

Tutorial - completed "explore basic app"


---

Fix [393](https://github.com/davidsowerby/krail/issues/393) NPE on logout

There was a debug statement using navigator.getCurrentNode(), which can be null if a a page has already been taken out of a user's authorised pages.  The debug can be useful, so just surrounded with  if null ...


---

Tutorial - fixed image


---

Tutorial completed the point where the basic application will run.  Includes a workaround for the Vaadin plugin version issue, and copying of themes.


---

Merge pull request [392](https://github.com/davidsowerby/krail/pull/392) from Odhrean/patch-1

Update tutorial00.md

---

Merge pull request [1](https://github.com/davidsowerby/krail/issues/1) from Odhrean/Odhrean-patch-1

Update tutorial00.md

---

Update tutorial00.md

the intellij gradle tool had problems to auto-import the dependency

---

Update tutorial00.md

added plugin-requirements in build.gradle and the missing step to generate the mentioned *.ipr file

---

Tutorial Documentation


---

Documentation


---

Update tutorial00.md

---

Update mkdocs.yml

---

Create tutorial00.md

---

Delete tutorial00

---

Create tutorial00

---
---

# [0.9.3](https://github.com/davidsowerby/krail/tree/0.9.3) (2015-05-19)

## Summary

- Released at version 0.9.3
- Amended release notes
- Release notes and version.properties generated
- Placeholder for documentation
- Updated version info
- Fix [388](https://github.com/davidsowerby/krail/issues/388) Vaadin 7.4.6
- Fix [378](https://github.com/davidsowerby/krail/issues/378) Guice 4.0
- Fix [379](https://github.com/davidsowerby/krail/issues/379) Vaadin 7.4.5
- Updated javadoc and corrected key detection
- Bintray upload changes
- See [391](https://github.com/davidsowerby/krail/issues/391) Options added to DefaultApplicationUI
- Adding docs folder and MkDocs file
- Various I18N improvements
- See [283](https://github.com/davidsowerby/krail/issues/283).  loadData() was called even when out of focus
- See [283](https://github.com/davidsowerby/krail/issues/283) ViewBase reconstructs components only when needed
- See [374](https://github.com/davidsowerby/krail/issues/374) Changes to ScopedUIProvider to reduce new application setup
- Fix [384](https://github.com/davidsowerby/krail/issues/384) ID inconsistently applied when class is enhanced
- Fix [383](https://github.com/davidsowerby/krail/issues/383) Fluent interface added to NavigationState
- Fix [382](https://github.com/davidsowerby/krail/issues/382) Navigator.navigateTo updates fragment
- Removed unused LabelKey and corrected test
- Option added to DefaultApplicationUI
- Fix [373](https://github.com/davidsowerby/krail/issues/373) Exclude pages from navigation
- Fix [256](https://github.com/davidsowerby/krail/issues/256) Position index added to Sitemap loaders
- Fixed test
- Fix [375](https://github.com/davidsowerby/krail/issues/375) File based Sitemap loading deprecated
- Fix [371](https://github.com/davidsowerby/krail/issues/371) ViewBase implements beforeBuild()
- See [374](https://github.com/davidsowerby/krail/issues/374) UIModule provides defaults
- Fix [372](https://github.com/davidsowerby/krail/issues/372) Change validation API version
- Javadoc only
- Fix [370](https://github.com/davidsowerby/krail/issues/370) Scoped UI init order
- DefaultUIModule added
- Update README.md


## Issues closed

### Fixes
- [370](https://github.com/davidsowerby/krail/issues/370) Locale changes fired before UI components constructed
- [372](https://github.com/davidsowerby/krail/issues/372) Widgetset not compiling
- [382](https://github.com/davidsowerby/krail/issues/382) Navigator.navigateTo(navigationState) throws NPE
- [384](https://github.com/davidsowerby/krail/issues/384) ID.getId() and getIdc() inconsistent for enhanced classes
- [387](https://github.com/davidsowerby/krail/issues/387) I18NProcessor misses enhanced objects
 

### Enhancements
- [371](https://github.com/davidsowerby/krail/issues/371) ViewBase to implement beforeBuild
- [373](https://github.com/davidsowerby/krail/issues/373) Exclude pages from navigation
- [375](https://github.com/davidsowerby/krail/issues/375) Deprecate file based sitemap definition
- [383](https://github.com/davidsowerby/krail/issues/383) Fluent interface for NavigationState
- [386](https://github.com/davidsowerby/krail/issues/386) ViewBase should annotate rootComponent @I18N
- [389](https://github.com/davidsowerby/krail/issues/389) I18N processing - handling of container components
 

### Tasks
- [256](https://github.com/davidsowerby/krail/issues/256) Add position index to Sitemap loaders
- [378](https://github.com/davidsowerby/krail/issues/378) Guice 4.0
- [379](https://github.com/davidsowerby/krail/issues/379) Vaadin 7.4.5
- [388](https://github.com/davidsowerby/krail/issues/388) Vaadin 7.4.6
 


## Detail

Released at version 0.9.3

---

Amended release notes


---

Release notes and version.properties generated

---

Placeholder for documentation


---

Updated version info


---

Fix [388](https://github.com/davidsowerby/krail/issues/388) Vaadin 7.4.6


---

Fix [378](https://github.com/davidsowerby/krail/issues/378) Guice 4.0


---

Fix [379](https://github.com/davidsowerby/krail/issues/379) Vaadin 7.4.5


---

Updated javadoc and corrected key detection

processTable and processGrid were looking for a LabelKey in columns - corrected to I18NKey


---

Bintray upload changes

dryRun=true by default (set by krail-master), unless overridden by individual projects


---

See [391](https://github.com/davidsowerby/krail/issues/391) Options added to DefaultApplicationUI

Limited usefulness until there is a way enabling the user to select what they want


---

Adding docs folder and MkDocs file


---

Various I18N improvements

The method for identifying fields with annotations has been simplified, and reduces the number of fields unnecessarily accessed.  Drill down options have been removed from all I18N annotations apart from @I18N itself.  No drill down now occurs unless a field or class is explicitly marked with @18N.

Fix [386](https://github.com/davidsowerby/krail/issues/386) Decided not to do this - the rules for drill down are clearer now, and typically the rootComponent is just a layout - the fields may well be held in a View

Fix [387](https://github.com/davidsowerby/krail/issues/387) Separated the identification of the class for the I18NProcessor target into I18NHostClassIdentifier.  The current default implementation only identifies Guice AOP enhanced classes, but could be easily extended for javassist and cglib etc

Fix [389](https://github.com/davidsowerby/krail/issues/389) Decided this does not actually work well in practice.  As now implemented, drill down only occurs if a component has an explicit @18N annotation (default is drillDown=true).


---

See [283](https://github.com/davidsowerby/krail/issues/283).  loadData() was called even when out of focus

Was using the UIBus to trigger a call to loadData, but that means that all views that have been created wihtin a UIScope would be called to load data, even if they are no longer active.  Modified to use direct interface call (ultimately from Navigator) so that load data is only called when the view becomes active.


---

See [283](https://github.com/davidsowerby/krail/issues/283) ViewBase reconstructs components only when needed

ViewBase delegates to a doBuild for sub-classes to implement, and uses a flag to decide whether a rebuild is necessary or not.  This removes the situation where the field components are reconstructed every time a View is selected.  It is still possible to force a rebuild by clearing the flag in the beforeBuild() method.

At loadData() method has been added, and is called by a @Handler for the AfterViewChangeBusMessage - it is empty by default, and may not be needed when a view is based on Vaadin containers.

The unnecessary translation of keys has not yet been addressed.


---

See [374](https://github.com/davidsowerby/krail/issues/374) Changes to ScopedUIProvider to reduce new application setup

ScopedUIProvider used to require sub-classing for any application which chose to implement its own UI, and the new sub-class required binding in a sub-class of DefaultUIModule.  There is now a simpler way to bind the UI class to the underlying Vaadin UIProvider with a one line change in a sub-class of  DefaultUIModule.  Sub-classing of ScopedUIProvider is now only required for applications which use multiple UI classes


---

Fix [384](https://github.com/davidsowerby/krail/issues/384) ID inconsistently applied when class is enhanced

An enhanced class name contains, for example, $$EnhancerByGuice3f556345 when taken from an instance.  This meant that ID.getId() and ID.getIdc()  return different results for an enhanced class.  Fixed by using ClassnameUtil to return the class name without the enhanced portion.
Also, DefaultErrorView logs the error as well as displaying it


---

Fix [383](https://github.com/davidsowerby/krail/issues/383) Fluent interface added to NavigationState


---

Fix [382](https://github.com/davidsowerby/krail/issues/382) Navigator.navigateTo updates fragment

 When Navigator.navigateTo(NavigationState) is called, the NavigationState is always updated using URIFragmentHandler.updateFragment.  This means the caller does not have to remember to do so, and also means that the calling method may not then need to inject URIFragmentHandler to do the update.


---

Removed unused LabelKey and corrected test


---

Option added to DefaultApplicationUI


---

Fix [373](https://github.com/davidsowerby/krail/issues/373) Exclude pages from navigation

The positionIndex for pages is utilised for identifying pages which should not be displayed in navigation components. A positionIndex of < 0 is excluded.  NoNavFilter is used for exclusion during the process of loading the navigation components.

UserSitemapNode now carries a copy of the positionIndex (as opposed to referencing the MasterSitemapNode), to offer the developer the potential to provide a different presentation order in navigation components, depending on some characteristic of the user.

Fix [256](https://github.com/davidsowerby/krail/issues/256) Position index added to Sitemap loaders

The Annotation and Direct sitemap modules and loaders handle a position index for pages which allows the order of pages to be specified (the position index is relative, that is, it is used to sort the page order and it does not therefore matter whether there are gaps in numbering). The File based sitemap has been deprecated and therefore not modified


---

Fix [256](https://github.com/davidsowerby/krail/issues/256) Position index added to Sitemap loaders

The Annotation and Direct sitemap modules and loaders handle a position index for pages which allows the order of pages to be specified (the position index is relative, that is, it is used to sort the page order and it does not therefore matter whether there are gaps in numbering). The File based sitemap has been deprecated and therefore not modified


---

Fixed test

Test failed as a result of changes for [374](https://github.com/davidsowerby/krail/issues/374)


---

Fix [375](https://github.com/davidsowerby/krail/issues/375) File based Sitemap loading deprecated


---

Fix [371](https://github.com/davidsowerby/krail/issues/371) ViewBase implements beforeBuild()

ViewBase provides an empty implementation of beforeBuild(), as this method is rarely used.  Removed empty implementations from existing Views.


---

See [374](https://github.com/davidsowerby/krail/issues/374) UIModule provides defaults

UIModule was previously abstract and had to be sub-classed for every application.  It has been renamed DefaultUIModule, and uses DefaultApplicationUI to remove the need for sub-classing.  Other potential areas for simplification still to be looked at include the reworking of ScopedUIProvider so that it does not need to be sub-classed for a different UI class;  the application title is currently specified in DefaultUIModule - perhaps this should be moved to the ServletModule, as that has to be defined for each application.


---

Fix [372](https://github.com/davidsowerby/krail/issues/372) Change validation API version

This also removes the unwrap method of Krail's SimpleContext.


---

Javadoc only


---

Fix [370](https://github.com/davidsowerby/krail/issues/370) Scoped UI init order

CurrentLocale was being set up from the current environment before the UI had been constructed - this only occurred when the UI deferred component construction to the doLayout method, as opposed to doing it in its own constructor.  The order has been changed in the ScopedUI.init() method so that locale changes do not happen until after the layout has been completed.


---

DefaultUIModule added

When a new application is being created, this enables the use of DefaultApplicationUi with reduced setup configuration


---

Update README.md

---
---

# [0.9.2](https://github.com/davidsowerby/krail/tree/0.9.2) (2015-04-20)

## Summary

- Released, see tag for version
- Generated Release Notes
- Updated version information
- Fix [369](https://github.com/davidsowerby/krail/issues/369) Upgrade to Vaadin 7.4.4
- Fix [301](https://github.com/davidsowerby/krail/issues/301) Database source for I18N patterns
- See [301](https://github.com/davidsowerby/krail/issues/301) Interfaces for I18NPattern DAOs
- Fix [360](https://github.com/davidsowerby/krail/issues/360) Fix [357](https://github.com/davidsowerby/krail/issues/357) Multiple persistence Units and persistence for Option
- DAOs constructed, but no tests yet
- SubPagePanel handling of Navigator initial state
- Related to [362](https://github.com/davidsowerby/krail/issues/362), ServiceTest needs TestEventBusModule
- Fix [366](https://github.com/davidsowerby/krail/issues/366) NPE from BasicForest.getChildren()
- Fix [365](https://github.com/davidsowerby/krail/issues/365) DefaultErrorView message area made scrollable
- Fix [362](https://github.com/davidsowerby/krail/issues/362) DefaultEventBusHandler throws RuntimeException
- Fix [359](https://github.com/davidsowerby/krail/issues/359) Upgrade to Vaadin 7.4.3
- Fix [360](https://github.com/davidsowerby/krail/issues/360) Multiple persistence units
- See [357](https://github.com/davidsowerby/krail/issues/357) Changes to Option for persistence
- Updated README for Guice 4


## Issues closed

### Fixes
- [366](https://github.com/davidsowerby/krail/issues/366) BasicForest NPE when no children
 

### Enhancements
- [362](https://github.com/davidsowerby/krail/issues/362) DefaultEventBusErrorHandler should throw exception
 

### Tasks
- [301](https://github.com/davidsowerby/krail/issues/301) Database source for I18N
- [357](https://github.com/davidsowerby/krail/issues/357) Persistence for Option
- [359](https://github.com/davidsowerby/krail/issues/359) Vaadin 7.4.3
- [360](https://github.com/davidsowerby/krail/issues/360) Multiple data sources + instances
- [365](https://github.com/davidsowerby/krail/issues/365) Make error view scrollable
- [369](https://github.com/davidsowerby/krail/issues/369) Upgrade to Vaadin 7.4.4
 


## Detail

Released, see tag for version

---

Generated Release Notes


---

Updated version information


---

Fix [369](https://github.com/davidsowerby/krail/issues/369) Upgrade to Vaadin 7.4.4


---

Fix [301](https://github.com/davidsowerby/krail/issues/301) Database source for I18N patterns

The BundleReader interface has an implementation for a database source (simply using the generic PatternDao to access data), which can be configured within the I18NModule to provide another i18N pattern source.


---

See [301](https://github.com/davidsowerby/krail/issues/301) Interfaces for I18NPattern DAOs

JPA implementation provided by [2](https://github.com/davidsowerby/krail-jpa/issues/2)


---

Fix [360](https://github.com/davidsowerby/krail/issues/360) Fix [357](https://github.com/davidsowerby/krail/issues/357) Multiple persistence Units and persistence for Option

The implementation of persistence is currently limited to JPA, through the krail-jpa library, but that does support multiple persistence units, identifiable by annotation.   Common generic DAO interfaces have been provided in core Krail to support alternative persistence sources as and when required.  (Some specifically for Option).     [5](https://github.com/davidsowerby/krail-jpa/issues/5) and [1](https://github.com/davidsowerby/krail-jpa/issues/1) provide the JPA implementations for these interfaces. Persistence sources may not be completely swappable, but changes required should be minimal.


---

DAOs constructed, but no tests yet


---

SubPagePanel handling of Navigator initial state

 Navigator may not have moved to a valid navigation state before the SubPagePanel.build() is called;  was failing because Navigator.getCurrentNode() was returning null.  The error was being hidden prior to [362](https://github.com/davidsowerby/krail/issues/362)


---

Related to [362](https://github.com/davidsowerby/krail/issues/362), ServiceTest needs TestEventBusModule

Re-thrown exceptions from the EventBusErrorHandler causing tests to fail incorrectly


---

Fix [366](https://github.com/davidsowerby/krail/issues/366) NPE from BasicForest.getChildren()

The underlying graph returns null when none found.  Now converted to an empty list


---

Fix [365](https://github.com/davidsowerby/krail/issues/365) DefaultErrorView message area made scrollable


---

Fix [362](https://github.com/davidsowerby/krail/issues/362) DefaultEventBusHandler throws RuntimeException

Previously  was just logging an error, but that can hide failures.


---

Fix [359](https://github.com/davidsowerby/krail/issues/359) Upgrade to Vaadin 7.4.3


---

Fix [360](https://github.com/davidsowerby/krail/issues/360) Multiple persistence units

DAOs provided to support multiple persistence units.  When combined with JPA support provided by [5](https://github.com/davidsowerby/krail-jpa/issues/5) the developer can support multiple JPA persistence units within an application.  DAOs are generic, and the basis for an entity specific DAO also provided.


---

See [357](https://github.com/davidsowerby/krail/issues/357) Changes to Option for persistence

Modified the OptionDao to enable the persistence related elements to be better supported by persistence libraries


---

Updated README for Guice 4


---
---

# [0.9.1](https://github.com/davidsowerby/krail/tree/0.9.1) (2015-03-21)

## Summary

- Released, see tag for version
- Release Notes updates
- Release notes and version.properties generated
- Version update information
- READEM updates
- Added JProfiler to the README acknowledgements
- Fix [257](https://github.com/davidsowerby/krail/issues/257) Sort order of UserNavigationMenu
- Javadoc only
- Added an application-provided id for event buses
- Fix [347](https://github.com/davidsowerby/krail/issues/347) OptionCache configuration through OptionModule
- Fix [250](https://github.com/davidsowerby/krail/issues/250) Acknowledgements added
- Fix [324](https://github.com/davidsowerby/krail/issues/324) Intermittent test failure in ServiceTest
- Fix [294](https://github.com/davidsowerby/krail/issues/294) refactor UIModule
- Fix [353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2
- Fix [260](https://github.com/davidsowerby/krail/issues/260) Tomcat 8
- Fix [152](https://github.com/davidsowerby/krail/issues/152) ProvidedCompile
- Fix [38](https://github.com/davidsowerby/krail/issues/38) Dirty view handling
- Fix [352](https://github.com/davidsowerby/krail/issues/352) Corrected scope


## Issues closed

### Fixes
- [257](https://github.com/davidsowerby/krail/issues/257) NavTree and NavMenu sort differently
- [260](https://github.com/davidsowerby/krail/issues/260) Fails on Tomcat 8
- [324](https://github.com/davidsowerby/krail/issues/324) Time comparison failure - uk.q3c.krail.core.services.ServiceTest.monitorLogsStatusChange
- [347](https://github.com/davidsowerby/krail/issues/347) OptionCache not picking up configuration
- [352](https://github.com/davidsowerby/krail/issues/352) EventBusModule - scope of GlobalBus
 

### Tasks
- [152](https://github.com/davidsowerby/krail/issues/152) providedCompile for javax.servlet
- [250](https://github.com/davidsowerby/krail/issues/250) Acknowledge flag icons
- [294](https://github.com/davidsowerby/krail/issues/294) UIModule content review
- [353](https://github.com/davidsowerby/krail/issues/353) Upgrade to Vaadin 7.4.1
- [38](https://github.com/davidsowerby/krail/issues/38) dirty view handling
 


## Detail

Released, see tag for version

---

Release Notes updates


---

Release notes and version.properties generated

---

Version update information


---

READEM updates


---

Added JProfiler to the README acknowledgements


---

Fix [257](https://github.com/davidsowerby/krail/issues/257) Sort order of UserNavigationMenu

The compareTo method was using the node label for comparison.  This has been corrected to use the collation key


---

Javadoc only


---

Added an application-provided id for event buses


---

Fix [347](https://github.com/davidsowerby/krail/issues/347) OptionCache configuration through OptionModule


---

Fix [250](https://github.com/davidsowerby/krail/issues/250) Acknowledgements added


---

Fix [324](https://github.com/davidsowerby/krail/issues/324) Intermittent test failure in ServiceTest

Corrected the use of LocalDateTime.now() in ServiceMonitor.serviceStatusChange() which was introducing a possibility of small, but incorrect, time differences


---

Fix [294](https://github.com/davidsowerby/krail/issues/294) refactor UIModule

Moved DefaultConverterFactory to a new module, DataModule
Moved binding for UserStatusPanel to StandardComponentModule
Renamed StandardComponentModule to DefaultComponentModule


---

Fix [353](https://github.com/davidsowerby/krail/issues/353) Vaadin 7.4.2

Ticket was for 7.4.1 but 7.4.2 has just been released.  Had to undo the fix of [152](https://github.com/davidsowerby/krail/issues/152), as it was causing mock to fail for VaadinSession.  Raised a new ticket [354](https://github.com/davidsowerby/krail/issues/354).
rechecked and eliminated some 'force' statements in the Gradle ResolutionStrategy


---

Fix [260](https://github.com/davidsowerby/krail/issues/260) Tomcat 8

Was previously failing on Tomcat 8, but now works.  No specific action taken to fix it, but suspect it may have been earlier classpath version conflicts.  Updated README


---

Fix [152](https://github.com/davidsowerby/krail/issues/152) ProvidedCompile

Used the war plugin for providedCompile


---

Fix [38](https://github.com/davidsowerby/krail/issues/38) Dirty view handling

A ViewChangeRule provides an interception point for a Krail developer to apply logic to allow / disallow navigation to a new View.  Typically this would be used to check for a dirty view before allowing progress.  The default implementation always allows progression.


---

Fix [352](https://github.com/davidsowerby/krail/issues/352) Corrected scope

Added facilities to UIScope and VaadinSessionScope to verify whether they contain a specific instance.  Helps check Guice configuration.


---
---
