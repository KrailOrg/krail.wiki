
# Change Log for krail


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

# [0.9.0](https://github.com/davidsowerby/krail/tree/0.9.0) (2015-03-14)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Updated README
- Updated version information
- Fix [351](https://github.com/davidsowerby/krail/issues/351) UserSitemap listeners replaced by Event Bus
- Fix [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus
- Sync / Async bus creation was the wrong way round
- Fix [348](https://github.com/davidsowerby/krail/issues/348) Services uses Event Bus instead of listeners
- Fix [293](https://github.com/davidsowerby/krail/issues/293) Duplicated test utility classes removed
- See [348](https://github.com/davidsowerby/krail/issues/348) ServiceListener replaced by event bus
- Fix [349](https://github.com/davidsowerby/krail/issues/349) Auto subscribe to Event Bus
- Change to error message only, no functional change
- Fix [345](https://github.com/davidsowerby/krail/issues/345) Locale change listeners replaced by event bus
- Fix [264](https://github.com/davidsowerby/krail/issues/264) EventBus replaces UserStatus
- Fix [342](https://github.com/davidsowerby/krail/issues/342) Scopes corrected
- Fix [327](https://github.com/davidsowerby/krail/issues/327) Immutable MasterSitemapNode
- See [340](https://github.com/davidsowerby/krail/issues/340) Annotation added for quality review
- Fix [341](https://github.com/davidsowerby/krail/issues/341) Shiro updated to version 1.2.3
- Fix [339](https://github.com/davidsowerby/krail/issues/339) Invalid message length from Atmosphere
- Fix [338](https://github.com/davidsowerby/krail/issues/338) Exceptions not handled
- Fix [304](https://github.com/davidsowerby/krail/issues/304) Change to logback


## Issues closed

### Fixes
- [338](https://github.com/davidsowerby/krail/issues/338) Exceptions not logged
- [339](https://github.com/davidsowerby/krail/issues/339) Invalid message length from Atmosphere
- [342](https://github.com/davidsowerby/krail/issues/342) Scope differences incorrectly handled, Navigator and UserStatus
 

### Enhancements
- [264](https://github.com/davidsowerby/krail/issues/264) Remove UserStatus,
- [349](https://github.com/davidsowerby/krail/issues/349) Auto register with service bus ?
 

### Tasks
- [293](https://github.com/davidsowerby/krail/issues/293) krail.testUtils
- [304](https://github.com/davidsowerby/krail/issues/304) switch to logback
- [327](https://github.com/davidsowerby/krail/issues/327) UserSitempapNode to use copy of MasterSitemapNode
- [341](https://github.com/davidsowerby/krail/issues/341) shiro to version 1.2.3
- [345](https://github.com/davidsowerby/krail/issues/345) Use event bus to replace LocaleChangeListener
- [346](https://github.com/davidsowerby/krail/issues/346) Use event bus to replace ViewChangeListener
- [348](https://github.com/davidsowerby/krail/issues/348) eventBus to replace ServiceChangeListener
- [351](https://github.com/davidsowerby/krail/issues/351) Replace UserSitemapListener with EventBus
 


## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Updated README


---

Updated version information


---

Fix [351](https://github.com/davidsowerby/krail/issues/351) UserSitemap listeners replaced by Event Bus


---

Fix [346](https://github.com/davidsowerby/krail/issues/346) ViewChangeListeners replaced by Event Bus

View changes events passed through @UIBus. @SubscribeTo is now @Inherited


---

Sync / Async bus creation was the wrong way round


---

Fix [348](https://github.com/davidsowerby/krail/issues/348) Services uses Event Bus instead of listeners

All the Service messages are routed through a @GlobalBus scope Event Bus.  All Services are automatically subscribed in order to manage dependencies between services.


---

Fix [293](https://github.com/davidsowerby/krail/issues/293) Duplicated test utility classes removed

Consolidated into krail-testUtil


---

See [348](https://github.com/davidsowerby/krail/issues/348) ServiceListener replaced by event bus

All services (through AbstractService) are set up to publish status changes through the @GlobalBus.  The ServicesMonitorModule is renamed ServiceModule, as it now does more to initialise services - an injection listener intercepts and injects the global event bus, and subscribes the service to the bus.

There is no longer a need to register services with the ServicesMonitor, it is done during service init().


---

Fix [349](https://github.com/davidsowerby/krail/issues/349) Auto subscribe to Event Bus

The EventBusModule auto-subscribes objects annotated with @Listener to a specific bus, using an InjectionListener.  The bus is selected by logic in EventBusModule, or can be overridden by a @SubscribeTo.  This means that the bus does not need to be injected to a subscriber, only to a publisher.


---

Change to error message only, no functional change


---

Fix [345](https://github.com/davidsowerby/krail/issues/345) Locale change listeners replaced by event bus

Locale change listeners using the publish-subscribe model of the event bus (using a Vaadin Session scoped bus)


---

Fix [264](https://github.com/davidsowerby/krail/issues/264) EventBus replaces UserStatus

Integrated an event bus (MBassador) to replace the Observer pattern of UserStatus.


---

Fix [342](https://github.com/davidsowerby/krail/issues/342) Scopes corrected

DefaultNavigator made @UIScoped
DefaultSitemapService made @Singleton

Handling of standard pages in the sitemap improved.  There is no longer a need to explicitly add standard pages, they are detected from the page key.

UserSitemap always holds all standard pages keys, plus an additional mapping of uri to page key.  This is required because not all nodes will be in the UserSitemap, and the uri() method may not return a result.

The is***Uri methods move to Sitemap from UserSitemap


---

Fix [327](https://github.com/davidsowerby/krail/issues/327) Immutable MasterSitemapNode

Rather than make multiple copies of MasterSitemapNodes (one per UserSitemap), MasterSitemapNode is now immutable.  This has required some changes to the process of constructing them, as the logic for that is dispersed.  In the process of testing this, found a bug in the way the Navigator scope is handled (see [342](https://github.com/davidsowerby/krail/issues/342)).  This commit therefore fails the Login_Navigation_Rule test in TestApp, pending a fix for #342


---

See [340](https://github.com/davidsowerby/krail/issues/340) Annotation added for quality review


---

Fix [341](https://github.com/davidsowerby/krail/issues/341) Shiro updated to version 1.2.3


---

Fix [339](https://github.com/davidsowerby/krail/issues/339) Invalid message length from Atmosphere

Minor change to krail.gradle but problem actually fixed by cleaning up version conflicts in master build, see [15](https://github.com/davidsowerby/krail-master/issues/15)


---

Fix [338](https://github.com/davidsowerby/krail/issues/338) Exceptions not handled

The ErrorHandler needed to be explicitly set in VaadinSession as well as the UI


---

Fix [304](https://github.com/davidsowerby/krail/issues/304) Change to logback

Logback incorporated into the build, LogMonitor updated and configuration files changed.


---
---

# [0.8.1](https://github.com/davidsowerby/krail/tree/0.8.1) (2015-03-01)

## Summary

- Released, see tag for version
- Edited release notes and Readme
- Release notes and version.properties generated
- Updated version information
- Fix [333](https://github.com/davidsowerby/krail/issues/333) Upgrade to Vaadin 7.4.0
- Merge remote-tracking branch 'origin/develop' into develop
- Fix [298](https://github.com/davidsowerby/krail/issues/298) Option descriptions provided, reworked Option API
- Fix [298](https://github.com/davidsowerby/krail/issues/298) Option descriptions provided, reworked Option API
- Fix [299](https://github.com/davidsowerby/krail/issues/299) Option uses cache
- Merge branch 'krail299-2' into develop
- Fix [328](https://github.com/davidsowerby/krail/issues/328) Check DefaultOption is initialised
- Fix [198](https://github.com/davidsowerby/krail/issues/198) Options with UserHierarchy
- Fix [328](https://github.com/davidsowerby/krail/issues/328) Check DefaultOption is initialised
- Fix [330](https://github.com/davidsowerby/krail/issues/330) rename UserOption to Option
- Fix [329](https://github.com/davidsowerby/krail/issues/329) Upgrade to Vaadin 7.3.10


## Issues closed

### Enhancements
- [328](https://github.com/davidsowerby/krail/issues/328) DefaultUserOption.get() check for null
 

### Tasks
- [198](https://github.com/davidsowerby/krail/issues/198) Implement System Options
- [298](https://github.com/davidsowerby/krail/issues/298) Add description to user option
- [299](https://github.com/davidsowerby/krail/issues/299) Cache for UserOption
- [329](https://github.com/davidsowerby/krail/issues/329) Upgrade to Vaadin 7.3.10
- [330](https://github.com/davidsowerby/krail/issues/330) Rename UserOption to Option
- [333](https://github.com/davidsowerby/krail/issues/333) Upgrade to Vaadin 7.4
 


## Detail

Released, see tag for version

---

Edited release notes and Readme


---

Release notes and version.properties generated

---

Updated version information


---

Fix [333](https://github.com/davidsowerby/krail/issues/333) Upgrade to Vaadin 7.4.0


---

Merge remote-tracking branch 'origin/develop' into develop

Conflicts:
	src/main/java/uk/q3c/krail/core/user/opt/OptionKey.java


---

Fix [298](https://github.com/davidsowerby/krail/issues/298) Option descriptions provided, reworked Option API

An OptionDescriptor is provided to support, for example, the creation of a form allowing users to set option values, using I18NKeys for Option names and descriptions.
Simplified the Option API by using OptionKey rather than discrete values.


---

Fix [298](https://github.com/davidsowerby/krail/issues/298) Option descriptions provided, reworked Option API

An OptionDescriptor is provided to support, for example, the creation of a form allowing users to set option values, using I18NKeys for Option names and descriptions.
Simplified the Option API by using OptionKey rather than discrete values.


---

Fix [299](https://github.com/davidsowerby/krail/issues/299) Option uses cache

Using Guava cache, set up via a configuration object in OptionModule, with key construction supporting the use of highest, lowest and specific values from a UserHierarchy


---

Merge branch 'krail299-2' into develop

Conflicts:
	src/main/java/uk/q3c/krail/core/user/opt/DefaultOption.java
	src/main/java/uk/q3c/krail/core/user/opt/DefaultOptionStore.java
	src/main/java/uk/q3c/krail/core/user/opt/Option.java
	src/main/java/uk/q3c/krail/core/user/opt/OptionKey.java
	src/main/java/uk/q3c/krail/core/user/opt/OptionModule.java
	src/main/java/uk/q3c/krail/core/user/opt/OptionStore.java
	src/main/java/uk/q3c/krail/core/user/profile/DefaultUserHierarchy.java
	src/main/java/uk/q3c/krail/core/user/profile/SimpleUserHierarchy.java
	src/main/java/uk/q3c/krail/core/user/profile/UserHierarchy.java
	src/main/java/uk/q3c/krail/i18n/LabelKey.java
	src/test/java/uk/q3c/krail/core/user/opt/DefaultOptionTest.java
	src/test/java/uk/q3c/krail/core/user/opt/OptionKeyTest.java
	src/test/java/uk/q3c/krail/core/user/profile/SimpleUserHierarchyTest.java
	src/test/resources/Labels.ref
	src/test/resources/Labels_de.ref
	src/test/resources/Labels_en_GB.ref
	src/test/resources/Labels_it.ref


---

Fix [328](https://github.com/davidsowerby/krail/issues/328) Check DefaultOption is initialised

A call to get() is checked to ensure that context has been set, and an explanatory exception raised if not.  Also renamed the configure() method to init()

Fix [198](https://github.com/davidsowerby/krail/issues/198) Options with UserHierarchy

UserHierarchy introduced to enable representation of any user-related hierarchy (org. structure, location etc).  This is now used by Option to provided hierarchical options where the topmost level (the user) overrides lower levels (which could be 'system' or anything else.  DefaultOptionStore has been modified to support the new structure.

Extended the null checking added in [328](https://github.com/davidsowerby/krail/issues/328) to all get, set and delete methods of DefaultOption

See [299](https://github.com/davidsowerby/krail/issues/299).  Cache added for ranked hierarchy

Modified the OptionCacheKey for use in highest, lowest and specific cases. API organised better for Dao and OptionStore.
Daos injected as providers. UserHierarchy added with support for highest and lowest rank.
Cache testing improved.  getLowest and getSpecifc added to Option.
OptionKey key now I18N.  BundleWriter outputs sorted alphabetically by key


---

Fix [198](https://github.com/davidsowerby/krail/issues/198) Options with UserHierarchy

UserHierarchy introduced to enable representation of any user-related hierarchy (org. structure, location etc).  This is now used by Option to provided hierarchical options where the topmost level (the user) overrides lower levels (which could be 'system' or anything else.  DefaultOptionStore has been modified to support the new structure.

Extended the null checking added in [328](https://github.com/davidsowerby/krail/issues/328) to all get, set and delete methods of DefaultOption


---

Fix [328](https://github.com/davidsowerby/krail/issues/328) Check DefaultOption is initialised

A call to get() is checked to ensure that context has been set, and an explanatory exception raised if not.  Also renamed the configure() method to init()


---

Fix [330](https://github.com/davidsowerby/krail/issues/330) rename UserOption to Option


---

Fix [329](https://github.com/davidsowerby/krail/issues/329) Upgrade to Vaadin 7.3.10


---
---

# [0.8.0](https://github.com/davidsowerby/krail/tree/0.8.0) (2015-02-16)

## Summary

- Released, see tag for version
- Release notes and version.properties generated
- Fix [326](https://github.com/davidsowerby/krail/issues/326) Corrected relative file path in tests
- Fix [323](https://github.com/davidsowerby/krail/issues/323) Resolve failure on non-English platform
- Javadoc correction
- Update version information
- fix [322](https://github.com/davidsowerby/krail/issues/322) Rectified failure after login
- Fix [321](https://github.com/davidsowerby/krail/issues/321) Simpler I18N - annotated Annotations
- Fix [316](https://github.com/davidsowerby/krail/issues/316) Clarify terminology for I18N, no functional changes
- Fix [313](https://github.com/davidsowerby/krail/issues/313) Single Subject instance for duration of VaadinSession
- Fix [318](https://github.com/davidsowerby/krail/issues/318). Introduce navigation rules to make Navigator response to login & logout more flexible
- Fix [35](https://github.com/davidsowerby/krail/issues/35) JSR303 (Apache Bval) integrated with Krail I18N
- Fix [286](https://github.com/davidsowerby/krail/issues/286) Corrected tests which fail on Windows only
- See [286](https://github.com/davidsowerby/krail/issues/286) .gitattributes added


## Issues closed

### Fixes
- [286](https://github.com/davidsowerby/krail/issues/286) File load behaves differently on Windows
- [322](https://github.com/davidsowerby/krail/issues/322) Login fails if the first page
- [323](https://github.com/davidsowerby/krail/issues/323) Test failure ClassBundleReaderTest
 

### Quality
- [326](https://github.com/davidsowerby/krail/issues/326) Test Failures when run through IDE on Ubuntu_de
 

### Enhancements
- [318](https://github.com/davidsowerby/krail/issues/318) Navigator and DefaultNavigator shoul not handle userStatusChanged
- [321](https://github.com/davidsowerby/krail/issues/321) Annotated annotations for I18N
 

### Tasks
- [313](https://github.com/davidsowerby/krail/issues/313) Move ExampleUtil
- [316](https://github.com/davidsowerby/krail/issues/316) Review I18NModule javadoc
- [35](https://github.com/davidsowerby/krail/issues/35) Validation
 

### Documentation
- [316](https://github.com/davidsowerby/krail/issues/316) Review I18NModule javadoc
 


## Detail

Released, see tag for version

---

Release notes and version.properties generated

---

Fix [326](https://github.com/davidsowerby/krail/issues/326) Corrected relative file path in tests

Using TestResource to obtain the correct file path.  This has also made q3c-testUtil TestUtil redundant.  See [2](https://github.com/davidsowerby/q3c-testUtil/issues/2)


---

Fix [323](https://github.com/davidsowerby/krail/issues/323) Resolve failure on non-English platform

Class bundle now TestLbls_en added to enable tests to run when CurrentLocale is not Locale.UK as it usually is.  Noted that errors also occur if there is a properties file and a class of the same (fully qualified name).  This has been raised as [325](https://github.com/davidsowerby/krail/issues/325) but may not be worth fixing.  A note has been made in the documentation.

Some logging has been added, and some Javadoc corrctions also made
DefaultFileSitemapLoaderTest modified - it had been using a lable key which now clashes with renamed test resources


---

Javadoc correction


---

Update version information


---

fix [322](https://github.com/davidsowerby/krail/issues/322) Rectified failure after login

The UserSitemap correctly does not contain the login node in its map after login, but the NavigationRule was attempting to use it.  Provided some utility methods in UserSitemap to assist, isLoginUri(), isLogoutUri etc, and also modified the DefaultNavigator.currentNode() method to check specifically for the login node.

Also added some debug statements
Added equals() methods to Master and UserSitemapNode
Made DefaultMasterSitemap threadsafe (see #244)


---

Fix [321](https://github.com/davidsowerby/krail/issues/321) Simpler I18N - annotated Annotations

A much improved implementation removes the need for a quite few I18N support classes (I18NReader and the various Flex classes), and also makes it easier for a Krail developer to provide their own annotations.  @I18N & @I18NValue have been replaced by @Caption, @Description and @Value.  I18NModule can configure package prefixes to exclude from I18N drill down (for example 'com.vaadin'). Documentation has been updated.


---

Fix [316](https://github.com/davidsowerby/krail/issues/316) Clarify terminology for I18N, no functional changes

The javadoc, method naming and annotation naming were a bit confused between source, bundle and reader.  No functional changes have been made, but some lements have been re-named, and the javadoc revised.


---

Fix [313](https://github.com/davidsowerby/krail/issues/313) Single Subject instance for duration of VaadinSession

Previously new Subject instance created every time provider.get() was called, until authenticated, and only then was it stored in the VaadinSession.  Now stored in VaadinSession at first use, and therefore same instance always returned within a session.  SubjectProvider is no longer a Singleton.


---

Fix [318](https://github.com/davidsowerby/krail/issues/318). Introduce navigation rules to make Navigator response to login & logout more flexible

Create a Guice NavigationModule.  Move Navigator & URIHandler bindings from UIModule to NavigationModule.  Change UserStatusListener API to provide change of status with login / logout already identified.
The source of login / logout is passed to the rules to enable decisions based on what the source is.  The logic of the login rule is slightly different to the original code, it no longer expects current page to be the login page, and thus supports an embedded login component.


---

Fix [35](https://github.com/davidsowerby/krail/issues/35) JSR303 (Apache Bval) integrated with Krail I18N

Integration allows the use of existing javax and bval annotations without change, but also enables the use of Krail I18NKeys either in custom validators or by substitution;  these are implemented through KrailInterpolator.  BeanFieldGroup redeveloped to enable use with KrailInterpolator.  Documentation also completed at https://sites.google.com/site/q3cjava/validation#TOC-Move-all-translations-to-one-source


---

Fix [286](https://github.com/davidsowerby/krail/issues/286) Corrected tests which fail on Windows only

There were two different problems.  LoadReportBuilderTest.buildReport() was affected by differences in line ending characters. That was solved by using a line by line comparison (FileTestUtil.compare)

DefaultFileSitemapLoader2.multipleInputFiles was using a String constant to compare an expected file path - so suffered from differences in path separators in Windows. Solved by using a File object to retrieve the path.


---

See [286](https://github.com/davidsowerby/krail/issues/286) .gitattributes added

This should fix the problem identified by [286](https://github.com/davidsowerby/krail/issues/286) but cannot check without committing.


---
---

# [0.7.9](https://github.com/davidsowerby/krail/tree/0.7.9) (2015-01-31)

## Summary

- Released, see tag for version
- Refined README files
- Release notes and version.properties generated
- Release notes and version.properties generated
- Set version information
- Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.
- Fix [314](https://github.com/davidsowerby/krail/issues/314) Moved util package to q3c-testUtil
- Fix [313](https://github.com/davidsowerby/krail/issues/313) ExampleUtil moved to [q3c-testUtil](https://github.com/davidsowerby/q3c-testUtil) project
- Fix [311](https://github.com/davidsowerby/krail/issues/311) Upgrade to Vaadin 7.3.9. Also corrects fix to [305](https://github.com/davidsowerby/krail/issues/305)
- #Fix 305. Removes spurious @BindingAnnotation's from I18N annotations
- Fix [310](https://github.com/davidsowerby/krail/issues/310) IDEA project files removed from Git


## Issues closed

### Enhancements
- [310](https://github.com/davidsowerby/krail/issues/310) Remove IDEA project files from git
 

### Tasks
- [311](https://github.com/davidsowerby/krail/issues/311) Upgrade to Vaadin 7.3.9
- [313](https://github.com/davidsowerby/krail/issues/313) Move ExampleUtil
- [314](https://github.com/davidsowerby/krail/issues/314) Move util package to q3c-testUtil
 


## Detail

Released, see tag for version

---

Refined README files


---

Release notes and version.properties generated

---

Release notes and version.properties generated

---

Set version information


---

Updated README files to conform to q3c-gradle format.  See davidsowerby/krail-master#315.


---

Fix [314](https://github.com/davidsowerby/krail/issues/314) Moved util package to q3c-testUtil


---

Fix [313](https://github.com/davidsowerby/krail/issues/313) ExampleUtil moved to [q3c-testUtil](https://github.com/davidsowerby/q3c-testUtil) project


---

Fix [311](https://github.com/davidsowerby/krail/issues/311) Upgrade to Vaadin 7.3.9. Also corrects fix to [305](https://github.com/davidsowerby/krail/issues/305)

Upgraded to Vaadin 7.3.9.  The earlier fix to [305](https://github.com/davidsowerby/krail/issues/305) was incomplete, but is now correct.  The registeredAnnotations and registeredvalueAnnotations are now bound using annotations independent of I18N and I18NValue.  This removes, for example, the conflict of having an I18N annotation on a class where there also needs to be another @BindingAnnotation


---

#Fix 305. Removes spurious @BindingAnnotation's from I18N annotations


---

Fix [310](https://github.com/davidsowerby/krail/issues/310) IDEA project files removed from Git


---
---

# [0.7.8](https://github.com/davidsowerby/krail/tree/0.7.8) (2015-01-27)

## Summary

- Recovering failed fast-forward from release
- Updated version control file version.properties
- Reset after failed release task
- Release merge
- Moved most of the build to [krail-master](https://github.com/davidsowerby/krail-master)
- Cleaning up for release automation
- Verification before release process is in new Gradle custom task under q3c-gradle
- Restored multi-project build, regression tests green
- updated README
- krail-testUtil 1.0.3
- amended Release notes to link to issues
- Moved Release notes
- Updated Release notes
- Updated README and Release notes
- tests fixed for additional LabelKey,JPA
- removed 'persistence' - this will be in a separate library
- Fixes [265](https://github.com/davidsowerby/krail/issues/265)
- Fixes [269](https://github.com/davidsowerby/krail/issues/269)
- Update README.md
- Vaadin 7.3.7, test utils moved out to separate library
- downgraded to Vaadin 7.3.4, there are some problems with compiling widgetsets in 7.3.6, and better not to introduce version differences
- increment build version
- Replaced Joda DateTime with Java LocalDateTime, fixes [297](https://github.com/davidsowerby/krail/issues/297)
- Replaced Guava Optional with Java Optional fixes [296](https://github.com/davidsowerby/krail/issues/296)
- Removed @BindingAnnotation from UIScoped fixes [266](https://github.com/davidsowerby/krail/issues/266)
- Removed Velocity from build
- Upgraded to Vaadin 7.3.6, fixes [296](https://github.com/davidsowerby/krail/issues/296)
- Redesign I18N pattern handling again.  Now better suited to introducing database driven I18N, but still supports class and property files.  Integration with native ResourceBundle simplified.  I18N patterns cached at key level, PatternUtility introduced.  See [273](https://github.com/davidsowerby/krail/issues/273)
- Restructured I18N handling.  Changing to parameterless constructor for EnumResourceBundle
- New I18N functionality is being severely limited by existing Java ResourceBundle code.
- Re-designed UserOption, much simpler API, and enables the use of System options (see #198).  Regression tests passed.  Tests for new I18N and new UserOption still to be completed
- Remaining tests fixed apart from PropertiesBundleWriter and merge tests (currently ignored)
- Removed generic from I18NKey (decouples keys from class based implementation)
- Consider removing generic from I18NKey
- Remodelled solution see [273](https://github.com/davidsowerby/krail/issues/273), using a single PatternSource and multiple BundleReader and BundleWriter implementations.  All regression tests are green but more testing for this solution is needed.  Currently only ClassBundleReader and ClassBundleWriter implementation provided
- Transfer to laptop
- I18NKeys in Java maps (MapResourceBundle) have added functionality for auto-generating stubs and merging values from other sources.  See [273](https://github.com/davidsowerby/krail/issues/273)
- MapResourceBundle is enumMap, instance rather than static
- corrected logging in test, and updated README
- Clarified - not available in Maven Central
- Maven Central not yet available
- Corrected version number in repo snippets
- see [291](https://github.com/davidsowerby/krail/issues/291) Dependency on testUtil corrected, this is now on jcenter.  Eclipse plugin added to build.gradle and build tested with Eclipse. Publish tasks added.
- Update README.md


## Issues closed

### Fixes
- [266](https://github.com/davidsowerby/krail/issues/266) UIScoped should not be annotated with @BindingAnnotation,
- [269](https://github.com/davidsowerby/krail/issues/269) LoginExceptionHandler should provide the exception and AuthenticationException should not be reported as disabledAccount, but as genericException
- [287](https://github.com/davidsowerby/krail/issues/287) BasicForestTest fails under Java 8
 

### Tasks
- [265](https://github.com/davidsowerby/krail/issues/265) do not create the injector in contextDestroyed()
- [296](https://github.com/davidsowerby/krail/issues/296) Replace Guava Optional
- [297](https://github.com/davidsowerby/krail/issues/297) Replace Joda DateTime
 


## Detail

Recovering failed fast-forward from release


---

Updated version control file version.properties

---

Reset after failed release task


---

Release merge


---

Moved most of the build to [krail-master](https://github.com/davidsowerby/krail-master)


---

Cleaning up for release automation


---

Verification before release process is in new Gradle custom task under q3c-gradle


---

Restored multi-project build, regression tests green


---

updated README


---

krail-testUtil 1.0.3


---

amended Release notes to link to issues


---

Moved Release notes


---

Updated Release notes


---

Updated README and Release notes


---

tests fixed for additional LabelKey,JPA
version to 0.7.7


---

removed 'persistence' - this will be in a separate library


---

Fixes [265](https://github.com/davidsowerby/krail/issues/265)


---

Fixes [269](https://github.com/davidsowerby/krail/issues/269)


---

Update README.md

---

Vaadin 7.3.7, test utils moved out to separate library


---

downgraded to Vaadin 7.3.4, there are some problems with compiling widgetsets in 7.3.6, and better not to introduce version differences


---

increment build version


---

Replaced Joda DateTime with Java LocalDateTime, fixes [297](https://github.com/davidsowerby/krail/issues/297)


---

Replaced Guava Optional with Java Optional fixes [296](https://github.com/davidsowerby/krail/issues/296)


---

Removed @BindingAnnotation from UIScoped fixes [266](https://github.com/davidsowerby/krail/issues/266)


---

Removed Velocity from build


---

Upgraded to Vaadin 7.3.6, fixes [296](https://github.com/davidsowerby/krail/issues/296)


---

Redesign I18N pattern handling again.  Now better suited to introducing database driven I18N, but still supports class and property files.  Integration with native ResourceBundle simplified.  I18N patterns cached at key level, PatternUtility introduced.  See [273](https://github.com/davidsowerby/krail/issues/273)


---

Restructured I18N handling.  Changing to parameterless constructor for EnumResourceBundle


---

New I18N functionality is being severely limited by existing Java ResourceBundle code.


---

Re-designed UserOption, much simpler API, and enables the use of System options (see #198).  Regression tests passed.  Tests for new I18N and new UserOption still to be completed


---

Remaining tests fixed apart from PropertiesBundleWriter and merge tests (currently ignored)
Fixed [287](https://github.com/davidsowerby/krail/issues/287)


---

Removed generic from I18NKey (decouples keys from class based implementation)
Regression tests pass
Introduced Java 8, which also means [287](https://github.com/davidsowerby/krail/issues/287) needs to be fixed
Properties version of bundleReader & writer added but not yet passing tests
DefaultPatternSource tests need to be re-written


---

Consider removing generic from I18NKey


---

Remodelled solution see [273](https://github.com/davidsowerby/krail/issues/273), using a single PatternSource and multiple BundleReader and BundleWriter implementations.  All regression tests are green but more testing for this solution is needed.  Currently only ClassBundleReader and ClassBundleWriter implementation provided


---

Transfer to laptop


---

I18NKeys in Java maps (MapResourceBundle) have added functionality for auto-generating stubs and merging values from other sources.  See [273](https://github.com/davidsowerby/krail/issues/273)


---

MapResourceBundle is enumMap, instance rather than static


---

corrected logging in test, and updated README


---

Clarified - not available in Maven Central

---

Maven Central not yet available

---

Corrected version number in repo snippets

---

see [291](https://github.com/davidsowerby/krail/issues/291) Dependency on testUtil corrected, this is now on jcenter.  Eclipse plugin added to build.gradle and build tested with Eclipse. Publish tasks added.


---

Update README.md

---
---

# [0.6](https://github.com/davidsowerby/krail/tree/0.6) (2014-11-09)

## Summary

- cleaning up for merge with master
- update README.md
- tidy up
- krail now at top level, all tests green
- top level now krail, removed spurious module entries
- top level now krail
- renamed v7 krail, but has only changed project name not directory
- moved out all modules.  Left just with the main Krail library (still called V7)
- Cleanup after rename to krail-bench, regression tested
- cleaning up git
- Merge branch 'master' into develop
- cleaning up git
- renamed testbench krail-bench see [290](https://github.com/davidsowerby/krail/issues/290)
- IDEA control files
- IDEA control files
- Updated README
- krail.base renamed krail.core
- krail.base renamed krail.core
- pointed version test to demo (was testapp even in demo)
- Completed renaming apart from project names themselves.  All tests green
- Completed renaming apart from project names themselves.  All tests green
- Completed renaming apart from project names themselves.  All tests green
- Completed renaming apart from project names themselves.  V7 tests green
- Pages renamed to uk.q3c.krail from uk.co.v7
- Fixes [271](https://github.com/davidsowerby/krail/issues/271)
- Upgrade to Vaadin 7.3.4
- All tests green on both UK and non-UK platform (see #272)
- LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page
- Fixing test failures on non-UK platform
- Fix tests for non-UK platform
- See [273](https://github.com/davidsowerby/krail/issues/273) Re-implemented existing Translate functionality but with chaining enabled, and static translation maps defined through a PatternSource implementation
- Removed spurious locale=defaultLocale.  Expanded javadoc
- Explicit dependency on Vaadin Testbench added to testapp gradle build
- Removed currentLocale.setLocale from ScopedUI.init - it confuses the Locale setting model
- Locale.setDefault added to currentLocale.setLocale() see [271](https://github.com/davidsowerby/krail/issues/271)
-  Locale.setDefault(Locale.UK) added to setup of every test which uses Locale, to enable them to run on machines with non-English system settings.  See [271](https://github.com/davidsowerby/krail/issues/271)
- V7ViewChangeEvent cancellable fixes [270](https://github.com/davidsowerby/krail/issues/270)
- V7ViewChangeEvent contains fromState and toState.  See [270](https://github.com/davidsowerby/krail/issues/270)
- removed eclipse files. Fixes [285](https://github.com/davidsowerby/krail/issues/285)
- Logic added to DefaultCurrentLocale to make use of browser locale and user options.  see [271](https://github.com/davidsowerby/krail/issues/271).  Application default locale added to I18NModule
- Fixes [261](https://github.com/davidsowerby/krail/issues/261)
- Fixed error in I18N change cascade. see [280](https://github.com/davidsowerby/krail/issues/280), [272](https://github.com/davidsowerby/krail/issues/272)
- Translations added fixes [281](https://github.com/davidsowerby/krail/pull/281)
- Fixed demo and test app to use new I18NKey
- Fixes [248](https://github.com/davidsowerby/krail/issues/248)
- javadoc and removed translate2 classes
- Logic for looking up I18NKey value moved into Translate implementation.  Simplifies I18NKey interface
- I18NKey2 developed
- Translate is an interface, default implementation is MapTranslate. see [274](https://github.com/davidsowerby/krail/issues/274)
- Correctly eliminates duplicate jars in war
- Moving from helper methods in V7TestBenchTestCase to PageObject classes.  Found a what seems to be a bug in MenuBarElement (see #275).   Hacked version V7MenuBarElement) used as temporary workaround
- Moving from helper methods in V7TestBenchTestCase to PageElement classes
- Testbench changes: navtree allows selection by caption "path"
- web app builds delete Tomcat (webapp and war) files as part of cleanTest
- Migrated most tests to TestBench 4 elements.  The NavigationTree still needs doing.  PageObjects introduced to make the tests more modular.
- showresults task in demo and test app build
- Removed duplicate Jars from war
- Vaadin 7.3.2
- Vaadin 7.3.2
- Backed out TestBench 4 changes
- Further refinements to the V7View interface, to make it easier for user applications to control View construction and responses to navigation.
- Improved options for URL parameter processing in V7View, by adding a prepareView() call immediately after the view construction, thus the call order is:
- Correct error in demo and view modules (related to View changes)
- V7View hierarchy made more coherent
- Put in loop to hopefully prevent random test failure
- Split the check on timing of getLastStopTime() - fails now and then probably when the test runs too fast for a time difference to occur.
- Modified V7View interface.  setIds() is now init(), and is called after the View is constructed in the ViewFactory
- Implemented Serializable
- Standardising common Entity interface
- Adding commit function to BeanFieldGroup_I18N
- Made registerAnnotations methods protected so that they can be called from sub-classes
- Renamed BeanFieldSet to BeanFieldGroup_I18N
- Switched to Gradle wrapper.  All green
- Preparing to swicth to gradle wrapper
- moved TestUtils to src/main instead of src/test
- Updated Readme.md
- Added async=true to GuiceFilter in web.xml
- Merged back from master
- fixes [259](https://github.com/davidsowerby/krail/issues/259)
- removing error screenshots from git
- Clean up
- Cleaning up git for IDEA
- Cleaning up git for IDEA
- Copyright profile
- Upgraded to Vaadin 7.2.4, closes [252](https://github.com/davidsowerby/krail/issues/252)
- Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see [257](https://github.com/davidsowerby/krail/issues/257)
- All existing functional tests pass, but a couple more needed.  All unit tests green.
- Transfer to desktop
- Load options at start for subpage panel
- Fixed DefaultLocaleSelector to display current locale at start up
- locale switching fixed for breadcrumb and user status panel
- Fixed timing of navigation component loading (was only loading on second
- Unnecessary dependencies removed
- Unit tests green
- UserSitemapSorters added.  UserNavigationTree updated and re-tested,
- UserSitemap and MasterSitemap extracted to interfaces
- Beofre extracting Sitemap interfaces
- Move to laptop
- Reworked TreeCopier to use with NavigationMenu as well - a lot of
- Test re-written using MockUserSitemap
- Fixing tests, LabelKey.Home changed to Home_Page
- Separated Sitemap into MasterSitemap and UserSitemap
- Fixed StandardPageKey translation, and moved it to sitemap package
- Corrected test - log monitor was not being closed
- LocaleContainer added, with flag icons for the test app
- Added a couple of tests
- Test added
- Extract CurrentLocale to interface.
- Separated 18N value from caption and description (@I18NValue)
- removed redundant field
- All tests pass. Closes [150](https://github.com/davidsowerby/krail/issues/150)
- Reworked I18N translation.  Added component specific locale option
- Removed I18Listener
- Remove V72, was only used for investigation
- Renamed module
- removed a stray sysout
- Improved implementation of ApplicationTitle to remove need for
- Upgraded to Vaadin 7.1.13, closes [242](https://github.com/davidsowerby/krail/issues/242)
- removed fest.assert from tests, closes [210](https://github.com/davidsowerby/krail/issues/210)
- Layout of navigation buttons corrected
- removed stray logs
- TestAppUI and DemoUI now sub-classes of DefaultApplicationUI.  IMproved
- re-implemented login status handling, see [189](https://github.com/davidsowerby/krail/issues/189)
- Removed existing, poor, implementation of login status handling
- ViewFactory extracted to interface
- Added VaadinSession scope, fixes [241](https://github.com/davidsowerby/krail/issues/241)
- Tests working except for those logging in via Testbench.
- Fixed a number of tests, remove setPage() from the navigator (using
- Tidying up while investigating session scoping issue, see [241](https://github.com/davidsowerby/krail/issues/241).
- I18N for demo page title
- Javadoc only but fixes [134](https://github.com/davidsowerby/krail/issues/134)
- Fixes [235](https://github.com/davidsowerby/krail/issues/235)
- Updated README.md
- javadoc, config property names and README.md
- Made it possible to override ApplicationConfigurationModule
- Added an option to allow Push to be switched of through
- Automated test added, see [168](https://github.com/davidsowerby/krail/issues/168)
- Server Push is working, needs an automated functional test, see [168](https://github.com/davidsowerby/krail/issues/168)
- extracted common TestBench code to separate testbench sub-project
- Automated test for widgetset build and use but demo fails through with:
- Custom widgetset recognised, but needs automated test, see [239](https://github.com/davidsowerby/krail/issues/239)
- More control of Service dependencies.  Closes [237](https://github.com/davidsowerby/krail/issues/237)
- gradle, manageWidgetset returned to default of true
- removed redundant guartz entry
- Update README
- Test added
- Renaming
- Quartz integrated as a separate project (library).  Closes [47](https://github.com/davidsowerby/krail/issues/47)
- Jobs added to configuration via Guice, see [47](https://github.com/davidsowerby/krail/issues/47)
- javadoc
- Javadoc
- Javadoc
- TriggerListeners added, but had to use extended interface of
- Quartz service tested
- Added getSection() to InheritingConfiguration
- Improved separation of configuration of ApplicationConfiguration; needed
- Changed the loading order of ApplicationConfiguration to enable
- quartz dependencies added
- Upgrade to Vaadin 7.1.11
- ConfigUtils removed (no longer used).  Closes [114](https://github.com/davidsowerby/krail/issues/114)
- ApplicationConfigurationService populates an ApplicationConfiguration
- Update README.md
- Update README.md
- Gradle file modified to enable UI testing (TestBench), see [188](https://github.com/davidsowerby/krail/issues/188)
- Theme set for demo
- Removed buildView() from V7ViewBase constructor, causes problems with
- Timing changes for TestBench testing on Tomcat
- Added pause to make test more reliable
- Testing moved to Tomcat (as opposed to Jetty), which causes tests to
- Deployed on Tomcat, manual tests Ok, but automated tests failing to
- Using DemoServlet to provide widgetset parameter;  this works on Jetty
- Removed @V7Widgetset - injecting this does not work on Tomcat (but does
- Renamed BaseModule BaseServletModule
- Empty V7.ini put back into WEB-INF and .gitignore corrected
- log a warning instead of throwing an exception if V7.ini is missing.
- Jetty server port changed to 8001 to make it easier to test with Tomcat
- UserNavigationMenu added, closes [125](https://github.com/davidsowerby/krail/issues/125)
- removed redundant sitemap.properties from demo
- Added UI test for notifications, closes [229](https://github.com/davidsowerby/krail/issues/229)
- User notifications created and unit tested, see [229](https://github.com/davidsowerby/krail/issues/229)
- Completed SubpagesPanel, mostly by re-using the Breadcrumb.  Fixes [124](https://github.com/davidsowerby/krail/issues/124) 
- Breadcrumb component functioning correctly, although it is not the
- @RedirectFrom annotation provides a redirect option when using
- Updated README.md
- Custom widgetset compile and load working, all tests OK. Fixes [207](https://github.com/davidsowerby/krail/issues/207)
- Widgetset compiles and app runs.  Needs to be made more configurable
- Added a couple of checkNotNulls to the Sitemap
- Navigator is last to receive login status change.  Fixes [225](https://github.com/davidsowerby/krail/issues/225)
- Test for authorisation failure.  Tests refactored to make login / logout
- Fixes [223](https://github.com/davidsowerby/krail/issues/223)
- Sitemap allows for multiple redirects in getRedirectForxxx methods.
- Reverse the previous change - it was not supposed to be in the develop
- Replaced servlet and servlet mapping in web.xml with Servlet 3.0
- Updated README.md
- Updated README.md
- Upgrade to Vaadin 7.1.10   Closes [219](https://github.com/davidsowerby/krail/issues/219)
- Type in Javadoc.  The following were closed by earlier work on this
- Fixed the TestBench cases.  Introduced UITree as a test helper
- Included system management pages in demo, as a Guice module.  Demo runs,
- Redirect loop check implemented in DefaultSitemapChecker. Closes [130](https://github.com/davidsowerby/krail/issues/130)
- Page access control logic delegated to PageAccessController
- Redirect for empty URI.
- Fix to handle null label keys in DefaultUserNavigationtree
- Put facility for redirects in Direct and File sitemap loaders.  Cannot
- Corrected imports
- Made proper use of PagePermission, so that Shiro permissions (including
- Revised Sitemap further;  now supports the same categories of user
- FileSitemapLoader with multiple files, tests revised for use with
- Syntax of file based Sitemap less weird.  Public and private no longer
- Standard pages defined in a module
- Unit tests for Sitemap modules completed
- Switched to using all com.google.inject annotations instead of some
- Added missing unit tests (shell only)
- Rationalised the use of modules and loaders for the Sitemap, but still
- A substantial number of changes with wide ranging impact, but should
- Sitemap now contains instead of extends BasicForest to protect the
- Removed some redundant V7Ini code left behind from previous commit
- javadoc only
- Completed unit tests for DefaultSitemapService
- Changing to services based approach has fixed the test which previously
- SitemapService started by DefaultV7Navigator to ensure there is a
- SitemapService added  but incomplete.  Only file based sitemap included
- ResourceUtils throws exception if no VaadinService running 
- Added I18N to DefaultApplicationConfigurationService, see [204](https://github.com/davidsowerby/krail/issues/204)
- Introduced ApplicationConfigurationService, though it is not yet in use.
- AbstractServiceI18N added.  See [201](https://github.com/davidsowerby/krail/issues/201)
- ServicesMonitor completed.  Moved services package out of guice package.
- ServicesMonitor completed
- Redesign of Services layer, not quite complete but major components in
- Introduced assertj and replaced JUnit assertions with assertj assertions. Closes [209](https://github.com/davidsowerby/krail/issues/209)
- Tests for ServiceUtils
- Service ids added to interface
- Started dependency management for Services.  Jung library does not
- Moved the exclusion of NoAutoRegister annotated Services to the Listener
- Added option to annotate a Service with NoAutoRegister - service then
- Added some extra states to the Service, units tests for ServicesManager
- Services using Service interface, no need for annotations.  Basic test
- Moved validation of service object into the ServicesRegistry and added
- Corrected test name
- javadoc only
- @Provides for ServicesRegstry added to ServicesManagerModule to control
- BaseGuiceServletInjectorTest extended to included Services.  Works in
- Removed service type from ServicesRegistry.  It is never used
- Tested added for getInjector().  Closes [200](https://github.com/davidsowerby/krail/issues/200) 
- Changed to using com.google.inject.Provider throughout - some assignment
- Added ApplicationViewService
- Code copied from lelmarir lelmarir-remove_child_injector_and_services
- Upgraded to Vaadin 7.1.8   Closes [206](https://github.com/davidsowerby/krail/issues/206)
- Updated README.md
- Testbench tests re-instated
- Removed vaadin.* prefixes inside the vaadin closure of build.gradle
- Removed WebContent folder from demo, not used by Gradle
- Git having problems with a single summary test file nested a couple of folder deep.
- Removed test results, except test summary, updated .gitignore to store
- @Ignore TestBench tests pending licence selection
- Added a dummy test so Git saves the test folder in the orient project
- git ignoring widetsets
- Test results for previous commit
- Fixes [190](https://github.com/davidsowerby/krail/issues/190)
- Updated README.md
- Javadoc / comments correction only. Closes [194](https://github.com/davidsowerby/krail/issues/194)
- removed all references to Money, fixes [193](https://github.com/davidsowerby/krail/issues/193)
- Moved old orient persistence code into separate 'orient' sub-project,
- TranslateTest was added. (should have been in previous commit)
- Javadoc updates to Translate
- Javadoc update only
- Moved sitemap classes to navigate.sitemap package
- DemoLabelKeys renamed DemoLabelKey to be consistent
- Update Readme.md
- Upgraded to Vaadin 7.1.5
- Test results from merge of login branch
- Test reports should have been with previous commit
- Improvements to testing and test support.
- Abstracted out some test details for maintainability
- Login functionality working using manual merge of [166](https://github.com/davidsowerby/krail/pull/166) and the lelmarir
- Previous commit comment was wrong.  The last bit should read:
- Introduced use of VaadinSession to retain current Subject; modified
- All unit tests green, TestBench login test still to be written, although
- login works, but there are a couple of test failures from changing
- Added VaadinSessionManager.  Loads app but fails with "cookies not
- V7SecurityManager and SubjectProvider modified to use VaadinSession to
- Moved SubjectProvider to shiro package, fixes [171](https://github.com/davidsowerby/krail/issues/171)
- Update README.md
- Moved cross-project dependencies to the sub-project build.gradle files;
- Fixed test
- Simple navigation test using TestBench
- Bit of extra debug code
- Fixes [179](https://github.com/davidsowerby/krail/issues/179)
- Missed the properties an web.xml file during renaming
- renamed demo and test app root packages
- Moved views (except for standard view implementations and interfaces)
- DemoUI uses navigation components directly instead of via a view.
- ScopedUI was assuming that display panel was in the first layer of
- prevent loop in navigator caused by UserNavigationtree responding to URI
- UserNavigationTree responds to navigation state changes.  UIScoped removed from components, see [178](https://github.com/davidsowerby/krail/issues/178)
- Test written to ensure that all V7View implementations are UIScoped, and
- remove Eclipse generated files and standardise gitignore
- More cleaning up of Eclipse settings
- Added TestBench test stub
- removing Eclipse settings from Git
- Removing generated Eclipse file from demo
- Multi-project build includes testApp (doesn't do anything yet), renames
- Fixed NPE when calling ErrorView
- See#173. Multi-project Gradle build incorporates Gradle-Vaadin plugin
- Root project gradle files added to Git
- See [173](https://github.com/davidsowerby/krail/issues/173).  Gradle multi project build working with V7 and V7Demo in
- Multi-project build working, without impacting existing clones / forks,
- Test reports
- DefaultBreadcrumb was missing injection annotations.  Tests all green
- added bindings for "application view" components, and
- Change the use of AbstractComponent to Component in layouts.
- ApplicationViewLayout unit tested, but there is an outstanding issue
- Reverted to JUnit asserts, see [170](https://github.com/davidsowerby/krail/issues/170)
- Changing machine
- ApplicationViewLayout1 added, but not tested, see [92](https://github.com/davidsowerby/krail/issues/92)
- Test results - should have been with previous commit
- Removed setComponent method, and any references to changing a layout -
- HorizontalViewLayout added
- ViewConfig reworked for a better syntax.  Config passed from
- Moving to another machine
- Improved split handling; invalid split are ignored but do not raise
- Improved logic for creating Vertical (and Horizontal soon) view layout,
- build populations added
- Panels now laid out efficiently (minimising nesting) for
- VerticalViewLayout works to a point, but is nesting split panels deeper
- Renamed I18NValue to Translate
- Test results for previous commit
- ErrorView displays stack trace.  Closes [164](https://github.com/davidsowerby/krail/issues/164)
- Rename TestLabelKeys to TestLabelKey
- Tidied up I18N keys and values for consistency.  Introduced Notifier to
- Renamed all enum <...>keys classes to <...>key
- I18NKeys renamed I18NKey to be consistent with other enums
- Invalid URI entry is now handled using an exception and exception
- Invalid URI entry is now handled using an exception and exception
- Option naxLevel added to UserNavigationTree. Closes [127](https://github.com/davidsowerby/krail/issues/127)
- Update README.md
- Update README.md
- Merge branch 'develop'
- These should have been with previous commit
- UserNavigationTree sorts by Collation or insertion order.  Closes [133](https://github.com/davidsowerby/krail/issues/133)
- Added user option 'sorted ' to UserNavigationTree, see [133](https://github.com/davidsowerby/krail/issues/133). Added
- Collation key and locale added to SitemapNode to enable locale-sensitive
- Collation key and locale added to SitemapNode to enable locale-sensitive
- Additional test step
- Added tests
- Test added for unauthorised page access
- Merge branch 'develop'
- Fixed broken test.  Closes [159](https://github.com/davidsowerby/krail/issues/159)
- Completed [65](https://github.com/davidsowerby/krail/issues/65).  Changes to enable path based authorisation. Closes [65](https://github.com/davidsowerby/krail/issues/65)
- Completed [65](https://github.com/davidsowerby/krail/issues/65).  Changes to enable path based authorisation
- Removed UIScope from StrictURIHandler - this is a utility class and
- removed unnecessary @Override in SitemapProvider interface.  Checked
- Sitemap to provider mapping re-instated, and the test which fails under
- Tests successful (apart from 3 incomplete tests); app runs but does not
- added some debug statements, no code changes
- made BaseGucieInjectorTest potentially more useful but it still fails
- Updated tests.  2 BaseGuiceServletInjector tests fail when run under
- Updated test
- Navigation tests work with all pages public (logic is now in Navigator
- Context aware UserNavigationTree really is working correctly now. Closes
- Test results
- Context aware not working correctly.  See [143](https://github.com/davidsowerby/krail/issues/143)
- Corrected imports of Guava.  Made URIPermissionsFactory and interface -
- UserNavigationTree only shows pages for which user has view permissions.
- Javadoc only
- Changes to the DefaultRealm implementation to support path based
- javadoc
- Extended options to include map and list
- Introduced user options, with initial default, volatile storage
- Previous commit closes [148](https://github.com/davidsowerby/krail/issues/148)
- logout page excluded from display in UserNavigationTree
- Test results for previous commit
- Uses a Provider for the Shiro Subject, to keep closer to a DI paradigm
- Switch to javax.validation 1.0.0GA as needed by GWT.  Closes [149](https://github.com/davidsowerby/krail/issues/149)
- INclude test report in Git commit
- Fixed tests to run from Gradle.  Cause of difference is use of Guice in
- Better isolation in DefaultV7NavigatorTest, resolves test failures using
- Tests were failing because a non-standard folder structure used.
- Gradle loads dependencies, but does not seem to run tests
- Gradle build file added, but not picking up test dependencies
- Another tweak to the DefaultViewBase layout
- Tweaked the layout of DefaultViewBase
- Improved the DefaultErrorView.  Causes changes to constructors in other
- Upgrade to Vaadin 7.1.0.  There was a change to the Converter interface,
- Default views using UserNavigationTree, and a simple display of their
- Added several methods to BaseGuiceServletInjector to enable sub-classing
- Corrections and amendments made to Sitemap processing; some processing
- temporary commit to switch to another branch
- URITracker utility added
- Added facility to modify the location of standard pages. Closes [142](https://github.com/davidsowerby/krail/issues/142).
- moved key to name transformation to utility class so it can be re-used. 
- Transfer to desktop
- Changed public - secure defaults to be public - private. (Secure
- Standardised on use of URI not URL.
- Added new properties and sections to sitemap.properties.  
- Sitemap processing revised to enable better option selection, better
- Navigator injected into VerticalViewBase instead of pulling from event.
- checkRedirects modified to remove unnecessary URI reconstruction when a
- Removed testng Lists import and used new ArrayList<>()
- corrected behaviour of Sitemap.getRedirectFor(), now returns original
- removed redundant warning
- removed widgetset descriptor
- removed WebContent folder.  Moved orient.custom package to demo
- removed Tomcat and EAR libraries
- standardised use of apache commons.lang to commons.lang3
- Added ini parameter to BaseGuiceServletInjector.addAppModules. This is
- Accommodate more flexible test harness for UI instances
- OrientDb related classes moved to Demo project. All green
- Replaced some google.gwt  classes with same from google.common, removes
- Test fixed - all green
- Separated demo code, one test failure remains in V7 library tests,
- Slowly extracting the demo, still a lot of compile errors
- Import was incorrect DateTime type
- Returns child injector as it should - was previously returning the
- Breadcrumb and UserNavigationTree updated, see [122](https://github.com/davidsowerby/krail/issues/122), see [123](https://github.com/davidsowerby/krail/issues/123)
- Improved testing
- Documentation.  Extra output from console test
- UserNavigationTree has UIScope
- Error in resource bundle call
- Standardised on mixed case enums constants for I18N.  Modified
- Breadcrumb added, closes [123](https://github.com/davidsowerby/krail/issues/123)
- SitemapURIConverter added to alloww use of URIFragmentHandler without
- Refactoring - renaming components package to component
- UserNavigationTree fires v&Navigator when selection made. Closes [128](https://github.com/davidsowerby/krail/issues/128)
- UserNavigationTree added, closes [122](https://github.com/davidsowerby/krail/issues/122)
- Typo in method name.  Closes [118](https://github.com/davidsowerby/krail/issues/118)
- Tidied up comments
- Upgrade to Vaadin 7.0.5.  Fixes [120](https://github.com/davidsowerby/krail/issues/120)
- Changed to OreintDb 1.3.0 (from 1.4.0-SNAPSHOT) to remove a class cast
- redirection completed, all green
- Fixed module loading.  Sitemap loading correctly, redirection still to
- Test corrected to use new sitemap structure
- Sitemap reader, testing method changed to modify properties file
- append method added to SiteMap
- redirects introduced
- Standard pages moved into SiteMap, but not yet removed from V7Ini
- src property corrected in build.properties, see [116](https://github.com/davidsowerby/krail/issues/116)
- Text file based site map reader implemented and tested. All green
- BasicTree renamed BasicForest.  text() and toString() method modified to
- Split V7ViewModule into StandardViewModule and ApplicationViewModule.
- Re-introduced site map functionality.  
- DemoLabel changed to Vaadin 7.0.3
- BasicTree added
- Added the implementation of a V7DefaultConverterFactory to use Joda
- Introduced Joda Money, icnluding converts for OrientDB and for Vaadin
- HeaderBar and FooterBar moved to the demo
- Removed "baseUri" from Guice named parameters.  It is only used in UI
- Added test for incorrectly configured UI (missing inclusion of view
- Moved more of the View control logic into ScopedUI from BasicUI.  Should
- Made V7ViewModule abstract
- Use sub-classing of GuiceServletInjector
- DemoUIProvider moved out of the V7UIModule. V7UIModule now has an
- Somehow TestV7IniProvider was being used
- Improved separation of Guice modules between base code and app code
- Merge remote-tracking branch 'origin/master'
- removed surplus test
- bval guice extension added to Ivy
- I18N descriptions also checked
- FieldSet works with I18N, single level (not nested) properties
- Validation API added to Ivy
- Javadoc updates
- Update README.md
- Update README.md
- Renamed 'interpreter' to 'translator' for consistency
- Handles multiple I18N annotations.  Closes [98](https://github.com/davidsowerby/krail/issues/98)
- Refactoring - moved MessgaeFormat and A
- Removed redundant code
- Fixed test
- I18N sub-items to implement I18NListener.  Closes [95](https://github.com/davidsowerby/krail/issues/95)
- Changed references in I18NInterpreter to use the I18NKeys interface,
- I18N for table columns, see [10](https://github.com/davidsowerby/krail/issues/10), closes [94](https://github.com/davidsowerby/krail/issues/94)
- Test added.  Ini is populated in UITestBase
- More test coverage
- Test added
- Testing improved, some redundant code removed
- Tests added
- Simplified test using JMockit injection
- Tests added
- Even more improved UI tests
- Improved structure of UI test setup
- Use V7IniProvider to ensure loading of ini file.  Closes [96](https://github.com/davidsowerby/krail/issues/96)
- Used JMockit to test calls to static methods, but test could still be
- Added GuiceServletInjectorTest.  Works with 2 of 3 test methods, but
- Merge branch 'develop'
- Merge branch 'exceedlogins' into develop
- Merge branch 'develop'
- Added Guice scope to CurrentLocale. See [10](https://github.com/davidsowerby/krail/issues/10)
- I18N for basic Vaadin components provided through annotations.  Tables
- I18NInterpreter works with Caption and Description keys
- Javadoc correction
- Update README.md
- removed some stray System.out.println
- Created MessageFormat as a replacement for the Java standard version
- Basics of I18N in place see [10](https://github.com/davidsowerby/krail/issues/10)
- duplicate orientdb-core in ivy.xml (but one was an older version)
- Started the i18N task.
- Updated to OrientDB 1.4.0-SNAPSHOT to overcome deployment issue for
- Closes [88](https://github.com/davidsowerby/krail/issues/88)
- changed default demo logging db path
- Added test for creation of database if not extant
- Demo logging complete, closes [67](https://github.com/davidsowerby/krail/issues/67).
- Improved login form layout
- Corrected fragment handling during refresh, and start up
- Corrected message for authorisation button
- corrected navigation inconsistency in page refresh
- Home page 'Enter' button centred
- Monitoring in place but not checked for persistence.  Home page more
- ConfigUtil added
- Removed temporary checks
- Db settings loaded from ini file and injected via Guice.
- logging of access to demo implemented, but database is still hardocded
- Refactoring
- DAO test structure is more generic.  findAll() added to DAOBase
- OrientDb added, with skeleton DAO, custom entity serialisation for
- Using a Guice provider to replace SecurityUtils.getSecurityManager(). 
- Fixed the test, closes [79](https://github.com/davidsowerby/krail/issues/79)
- Tidied the class.simpleName() used to display current view name
- Beta 11 had a style bug.  Fixed in RC2
- Updated to RC2.  Closes [78](https://github.com/davidsowerby/krail/issues/78)
- Closes [76](https://github.com/davidsowerby/krail/issues/76)
- Test for View mapping for all standard pages. Closes [74](https://github.com/davidsowerby/krail/issues/74)
- Test for View mapping for all standard pages
- Default login behaviour and Standard pages implemented.  All green
- transfer to desktop
- transferring to laptop
- Application config amended for V7SecurityManager
- V7SecurityManagerTest green
- Further changes to test base to support mocked http session
- Started implementing V7SecurityManager. shiroIntegrationTestBase
- Navigator tests working except for account requests and listeners. 
- Move the common V7View elements from navigate package to view package 
- Some careless refactoring had duplicated a lot of the common View
- checkpoint
- Checkpoint
- Rewrote DefaultRealm. Closes [72](https://github.com/davidsowerby/krail/issues/72).  Closes [61](https://github.com/davidsowerby/krail/issues/61)
- Renamed DemoShiroWebModule DefaultShiroWebModule
- Moved HeaderBar & FooterBar to base package
- Removed unnecessary dependencies from StrictURIHandlerTest.  All green.
- Refactored test packages to reflect the structure of the app
- Removed TestModule, it was not doing anything
- Provided integrated Shiro test base classes.  All tests green. See [61](https://github.com/davidsowerby/krail/issues/61). 
- Corrected all tests except loginTest to use newly factored Shiro modules
- Factored out surplus Shiro modules.  Some text fixtures need fixing. 
- Moved some of the View classes
- LogoutView now bound properly
- More module re-organisation.  LogoutView needs putting in the right
- Closes [55](https://github.com/davidsowerby/krail/issues/55)
- UIModule created, bindings reallocated see [62](https://github.com/davidsowerby/krail/issues/62)
- V7ShiroModule set up for defaults see [62](https://github.com/davidsowerby/krail/issues/62)
- Improved the logic in UIScope, and also UITestBase. Closes [54](https://github.com/davidsowerby/krail/issues/54) and [64](https://github.com/davidsowerby/krail/issues/64)
- UI Test structure improved. UIScope no longer allows null entries, but
- Corrected urls on demo buttons
- Changed UIScope cache to TreeMap to reject nulls.  UIScope test still
- Should have been with last commit
- login logout functionality working, though too closely couple (see
- Authenticated method had a stray (debug) exception thrown
- All current unit tests green again, see [61](https://github.com/davidsowerby/krail/issues/61)
- Missing modules added, but SecurityManager not set up for testing. See
- Application title clearer
- Cosmetic changes
- Basic authentication and authorisation checks working with Shiro
- A bit of refactoring, because Guice was not seeing Authentication and
- Authorisation with annotations working, with exceptions captured and
- Shiro works with annotations, but no progress on url based "page"
- Added Apache licence text to some classes
- Trying to tidy up but Shiro now not seeing SecurityManager
- Moved the ShiroWebModule to demo where it should be
- Corrected version of Mycila library, and added mycila-mockito
- Beta11 stopped some styles from working
- refactoring and documentation
- refactoring again
- injected UI provider
- a bit more refactoring
- BaseFilter removed - redundant how injector created in context listener
- Major refactoring, closes [52](https://github.com/davidsowerby/krail/issues/52)
- User login hardcoded into ScopedUI, but forms the basis of a user
- Some refactoring.
- ShiroAopModule added see [37](https://github.com/davidsowerby/krail/issues/37)
- Shiro wiring done and app runs OK.  Shiro functionality not tested at
- Moves the injector creation to a context listener, instead of a filter. 
- Reworked UIScope.  Closes [18](https://github.com/davidsowerby/krail/issues/18), but tests not as good as I would like. 
- Corrected a couple of tests .. useBang was not correctly set.
- Documentation
- Shiro Ivy entries added, see [34](https://github.com/davidsowerby/krail/issues/34)
- Added thread scope,in preparation for persistence mainly. See [34](https://github.com/davidsowerby/krail/issues/34)
- chameleon styles broken in beta 11 closed [45](https://github.com/davidsowerby/krail/issues/45)
- For some reason these changed when cloned to Windows laptop
- Fixed the tests.  There was a change to the location parameter in
- upgraded to Vaadin beta11. Had to change Chameleon button style, posted
- Closes [43](https://github.com/davidsowerby/krail/issues/43)
- Refactoring
- Removes the use of injector for UI creation, but still needed for
- Removes the injector from creation of views.  Solves part of the
- Closes [41](https://github.com/davidsowerby/krail/issues/41)
- Changes colour with view closes [40](https://github.com/davidsowerby/krail/issues/40)
- INjected navigator complete, closes [31](https://github.com/davidsowerby/krail/issues/31)
- Navigator logic re-written using injection.  Fails when parameters
- refactoring
- No compile errors - but a lot more changes than I anticipated.  See [31](https://github.com/davidsowerby/krail/issues/31),
- closes [23](https://github.com/davidsowerby/krail/issues/23), widgetset moved and tested
- Widgetset moved, see [23](https://github.com/davidsowerby/krail/issues/23)
- This really closes [30](https://github.com/davidsowerby/krail/issues/30). Test fixed
- Closes [30](https://github.com/davidsowerby/krail/issues/30)
- Sidebar appears correctly when BasicProvider.select is set.
- Logo added. Closes [33](https://github.com/davidsowerby/krail/issues/33)
- Uses message area in FooterBar. Closes [27](https://github.com/davidsowerby/krail/issues/27)
- Commented out invalid test, see [26](https://github.com/davidsowerby/krail/issues/26)
- Cosmetic changes and restructured the views
- Made StrictURIDecoder serializable
- ErrorView added, closes [20](https://github.com/davidsowerby/krail/issues/20)
- A mechanism to remove UIScope cache entries when a UI is detached has
- Updated to Vaadin beta10, nothing broke.  Closes [25](https://github.com/davidsowerby/krail/issues/25)
- UIscope working, but still needs to clean up properly.  Cache entry is
- UIScope test fails
- Guice scope for UI created, seems to work but not properly tested. See
- Files copied across from old project
- ViewBase created to extract params from URI.  Closes [22](https://github.com/davidsowerby/krail/issues/22)
- Added the chameleon theme, but now need to use it properly.  See [17](https://github.com/davidsowerby/krail/issues/17)
- Separated SiteMap closes [21](https://github.com/davidsowerby/krail/issues/21)
- Closes [12](https://github.com/davidsowerby/krail/issues/12)
- Added page parameter handling. Closes [7](https://github.com/davidsowerby/krail/issues/7)
- logging added, with each output level going to a different file.  Closes
- Extracted FooterBar and injected it. Closes [13](https://github.com/davidsowerby/krail/issues/13)
- Using string constants for @Named injections
- Added page testing closes [14](https://github.com/davidsowerby/krail/issues/14), closes [8](https://github.com/davidsowerby/krail/issues/8)
- Closes [11](https://github.com/davidsowerby/krail/issues/11), although BasicServlet cannot be changed to constructor
- Views created by Guice, but still needs some tidying up.  See [8](https://github.com/davidsowerby/krail/issues/8)
- View switching into central panel working, though not yet using Guice
- uriFragment handled
- Works with beta9
- Guice injection with JUnit closes [3](https://github.com/davidsowerby/krail/issues/3)
- Guice dependencies added to Ivy
- removed widgetset from Git
- gradle file added but not used
- Source folder moved to src/main/java, see [2](https://github.com/davidsowerby/krail/issues/2)
- Source folder moved to src/main/java see [2](https://github.com/davidsowerby/krail/issues/2)
- Guice working
- Initial commit


## Issues closed

### Pull Requests
- [166](https://github.com/davidsowerby/krail/pull/166) Guice, Shiro, and Vaadin 7 Push
- [281](https://github.com/davidsowerby/krail/pull/281) Translations for German and some new LabelKey's
 

### Fixes
- [114](https://github.com/davidsowerby/krail/issues/114) Patch for ConfigUtil
- [128](https://github.com/davidsowerby/krail/issues/128) UserNavigationTree missing navigation
- [159](https://github.com/davidsowerby/krail/issues/159) UIScopeTest. uiScope2 fails
- [179](https://github.com/davidsowerby/krail/issues/179) Initial layout is wrong
- [18](https://github.com/davidsowerby/krail/issues/18) Injector not serailisable
- [180](https://github.com/davidsowerby/krail/issues/180) Demo login fails
- [181](https://github.com/davidsowerby/krail/issues/181) Build error in views project
- [200](https://github.com/davidsowerby/krail/issues/200) BaseGuiceServletInjector.getInjector() should build a new injector only if not already present
- [207](https://github.com/davidsowerby/krail/issues/207) Custom Widgetset not processed
- [223](https://github.com/davidsowerby/krail/issues/223) Logout to Login
- [224](https://github.com/davidsowerby/krail/issues/224) Multiple logout views
- [225](https://github.com/davidsowerby/krail/issues/225) Tree not expanding after login
- [233](https://github.com/davidsowerby/krail/issues/233) NavigationMenu does not rebuild after login
- [235](https://github.com/davidsowerby/krail/issues/235) AbstractServiceI18N null name key
- [241](https://github.com/davidsowerby/krail/issues/241) SessionScoped only works with UI
- [261](https://github.com/davidsowerby/krail/issues/261) Invalid URL - message incorrect
- [41](https://github.com/davidsowerby/krail/issues/41) URI not updated on view change
- [43](https://github.com/davidsowerby/krail/issues/43) Alternate UIs has disappeared
- [45](https://github.com/davidsowerby/krail/issues/45) Fire user message not working
- [54](https://github.com/davidsowerby/krail/issues/54) Fix UI tests
- [76](https://github.com/davidsowerby/krail/issues/76) Login panel missing from header
- [79](https://github.com/davidsowerby/krail/issues/79) LoginStatusPanel test invalid
 

### Quality
- [159](https://github.com/davidsowerby/krail/issues/159) UIScopeTest. uiScope2 fails
- [203](https://github.com/davidsowerby/krail/issues/203) Commit test summary only
- [79](https://github.com/davidsowerby/krail/issues/79) LoginStatusPanel test invalid
- [96](https://github.com/davidsowerby/krail/issues/96) Improve GuiceServletInjectorTest
 

### Enhancements
- [137](https://github.com/davidsowerby/krail/issues/137) Shiro initialisation
- [143](https://github.com/davidsowerby/krail/issues/143) Context aware UserNavigationTree
- [148](https://github.com/davidsowerby/krail/issues/148) Exclude Logout from UserNavigationTree
- [190](https://github.com/davidsowerby/krail/issues/190) Should not try to give a string representation of the Subject
- [201](https://github.com/davidsowerby/krail/issues/201) Some major changes
- [237](https://github.com/davidsowerby/krail/issues/237) Revise Service dependencies
- [248](https://github.com/davidsowerby/krail/issues/248) Translate also translates parameter
- [270](https://github.com/davidsowerby/krail/issues/270) NavigationAwareView
 

### Tasks
- [101](https://github.com/davidsowerby/krail/issues/101) UI should check Views for I18NListener
- [108](https://github.com/davidsowerby/krail/issues/108) Base I18NKey to use name
- [118](https://github.com/davidsowerby/krail/issues/118) typo in V7ShiroVaadinModule
- [12](https://github.com/davidsowerby/krail/issues/12) Move code to uk.co.q3c
- [120](https://github.com/davidsowerby/krail/issues/120) Upgrade to Vaadin 7.0.5
- [122](https://github.com/davidsowerby/krail/issues/122) User Navigation tree
- [123](https://github.com/davidsowerby/krail/issues/123) Breadcrumb component
- [124](https://github.com/davidsowerby/krail/issues/124) Subpages panel
- [125](https://github.com/davidsowerby/krail/issues/125) Navigation Menu
- [127](https://github.com/davidsowerby/krail/issues/127) User option for UserNavigationTree
- [13](https://github.com/davidsowerby/krail/issues/13) Inject BasicUI with Header etc 
- [130](https://github.com/davidsowerby/krail/issues/130) Full redirect loop check
- [133](https://github.com/davidsowerby/krail/issues/133) UserNavigationTree order
- [134](https://github.com/davidsowerby/krail/issues/134) ScopedUI uses string for page title
- [138](https://github.com/davidsowerby/krail/issues/138) Interfaces and default implementations for all Standard Pages
- [139](https://github.com/davidsowerby/krail/issues/139) Section change in sitemap.properties
- [14](https://github.com/davidsowerby/krail/issues/14) Enable JUnit testing of pages
- [140](https://github.com/davidsowerby/krail/issues/140) Additional properties in sitemap.properties
- [141](https://github.com/davidsowerby/krail/issues/141) Revised logic loading sitemap.properties
- [142](https://github.com/davidsowerby/krail/issues/142) Parse [standardPageRemapping]
- [145](https://github.com/davidsowerby/krail/issues/145) system account uri
- [147](https://github.com/davidsowerby/krail/issues/147) Upgrade to Vaadin 7.1.x
- [149](https://github.com/davidsowerby/krail/issues/149) Validation API version
- [150](https://github.com/davidsowerby/krail/issues/150) Review CurrentLocale
- [154](https://github.com/davidsowerby/krail/issues/154) Review public / private
- [164](https://github.com/davidsowerby/krail/issues/164) ErrorView to display stacktrace
- [165](https://github.com/davidsowerby/krail/issues/165) Check Breadcrumb status
- [169](https://github.com/davidsowerby/krail/issues/169) Rename buildUI
- [171](https://github.com/davidsowerby/krail/issues/171) Move SubjectProvider
- [173](https://github.com/davidsowerby/krail/issues/173) Github Multi project structure
- [188](https://github.com/davidsowerby/krail/issues/188) Move generic tests to test app
- [189](https://github.com/davidsowerby/krail/issues/189) Rewrite login status handling
- [19](https://github.com/davidsowerby/krail/issues/19) Navigator - longest URI logic
- [191](https://github.com/davidsowerby/krail/issues/191) Gradle version variables
- [192](https://github.com/davidsowerby/krail/issues/192) Remove persistence code
- [193](https://github.com/davidsowerby/krail/issues/193) Remove Money
- [197](https://github.com/davidsowerby/krail/issues/197) I18N for DefaultLoginView
- [20](https://github.com/davidsowerby/krail/issues/20) Error view
- [203](https://github.com/davidsowerby/krail/issues/203) Commit test summary only
- [206](https://github.com/davidsowerby/krail/issues/206) Upgrade to Vaadin 7.1.8
- [208](https://github.com/davidsowerby/krail/issues/208) Remove javax.inject
- [209](https://github.com/davidsowerby/krail/issues/209) Replace JUnit assertThat() with assertJ
- [21](https://github.com/davidsowerby/krail/issues/21) Separate Site Map
- [210](https://github.com/davidsowerby/krail/issues/210) Replace Fest asserts with assertj
- [216](https://github.com/davidsowerby/krail/issues/216) Standard page mapping separate
- [218](https://github.com/davidsowerby/krail/issues/218) Redirect by annotation
- [219](https://github.com/davidsowerby/krail/issues/219) Upgrade to Vaadin 7.1.10
- [222](https://github.com/davidsowerby/krail/issues/222) Sitemap reporting
- [229](https://github.com/davidsowerby/krail/issues/229) User notifier
- [23](https://github.com/davidsowerby/krail/issues/23) Widgetset to be refactored
- [234](https://github.com/davidsowerby/krail/issues/234) ApplicationConfiguration object
- [24](https://github.com/davidsowerby/krail/issues/24) UI Scoped injection
- [242](https://github.com/davidsowerby/krail/issues/242) Upgrade to Vaadin 7.1.13
- [245](https://github.com/davidsowerby/krail/issues/245) UserOptions as VaadinSessionScoped
- [25](https://github.com/davidsowerby/krail/issues/25) Test against beta10
- [252](https://github.com/davidsowerby/krail/issues/252) Upgrade to vaadin 7.2
- [259](https://github.com/davidsowerby/krail/issues/259) Upgrade to Vaadin 7.3
- [27](https://github.com/davidsowerby/krail/issues/27) Use message bar to demo UIScope 
- [271](https://github.com/davidsowerby/krail/issues/271) Browser Locale not used as initial locale in Locale-Selector
- [274](https://github.com/davidsowerby/krail/issues/274) Make Translate an Interface
- [285](https://github.com/davidsowerby/krail/issues/285) .classpath in TestUtil
- [3](https://github.com/davidsowerby/krail/issues/3) Unit test with Guice
- [31](https://github.com/davidsowerby/krail/issues/31) Inject Navigator
- [33](https://github.com/davidsowerby/krail/issues/33) Add logo to header
- [34](https://github.com/davidsowerby/krail/issues/34) Add persistence
- [40](https://github.com/davidsowerby/krail/issues/40) Make views obvious
- [46](https://github.com/davidsowerby/krail/issues/46) login
- [47](https://github.com/davidsowerby/krail/issues/47) Quartz
- [52](https://github.com/davidsowerby/krail/issues/52) Refactoring
- [55](https://github.com/davidsowerby/krail/issues/55) UIScopeModule contains demo code
- [57](https://github.com/davidsowerby/krail/issues/57) DefaultErrorHandler
- [59](https://github.com/davidsowerby/krail/issues/59) Handle authentication failure
- [61](https://github.com/davidsowerby/krail/issues/61) Testing inadequate
- [65](https://github.com/davidsowerby/krail/issues/65) Path based authorisation
- [67](https://github.com/davidsowerby/krail/issues/67) Demo access logging
- [7](https://github.com/davidsowerby/krail/issues/7) Page parameter handling
- [72](https://github.com/davidsowerby/krail/issues/72) Replace DemoRealm
- [74](https://github.com/davidsowerby/krail/issues/74) Exceeded logins
- [78](https://github.com/davidsowerby/krail/issues/78) Update to RC1
- [8](https://github.com/davidsowerby/krail/issues/8) Inject views
- [80](https://github.com/davidsowerby/krail/issues/80) Inject SecurityManager
- [9](https://github.com/davidsowerby/krail/issues/9) logging
- [94](https://github.com/davidsowerby/krail/issues/94) I18N Tables
- [95](https://github.com/davidsowerby/krail/issues/95) I18N Composite component
- [96](https://github.com/davidsowerby/krail/issues/96) Improve GuiceServletInjectorTest
- [98](https://github.com/davidsowerby/krail/issues/98) Multiple annotation types for i18N
 

### Documentation
- [175](https://github.com/davidsowerby/krail/issues/175) V7Views should be UIScoped
- [194](https://github.com/davidsowerby/krail/issues/194) Correct javadoc in BaseGuiceServletInjector
 


## Detail

cleaning up for merge with master


---

update README.md


---

tidy up


---

krail now at top level, all tests green


---

top level now krail, removed spurious module entries


---

top level now krail


---

renamed v7 krail, but has only changed project name not directory


---

moved out all modules.  Left just with the main Krail library (still called V7)


---

Cleanup after rename to krail-bench, regression tested


---

cleaning up git


---

Merge branch 'master' into develop

Conflicts:
	.idea/artifacts/Gradle___uk_q3c_krail_testbench___testbench_0_5_war.xml
	.idea/artifacts/Gradle___uk_q3c_krail_testbench___testbench_0_5_war__exploded_.xml
	.idea/artifacts/Gradle___uk_q3c_krail_views___views_0_5_war.xml
	.idea/artifacts/Gradle___uk_q3c_krail_views___views_0_5_war__exploded_.xml
	.idea/modules.xml


---

cleaning up git


---

renamed testbench krail-bench see [290](https://github.com/davidsowerby/krail/issues/290)


---

IDEA control files


---

IDEA control files


---

Updated README


---

krail.base renamed krail.core


---

krail.base renamed krail.core


---

pointed version test to demo (was testapp even in demo)


---

Completed renaming apart from project names themselves.  All tests green


---

Completed renaming apart from project names themselves.  All tests green


---

Completed renaming apart from project names themselves.  All tests green


---

Completed renaming apart from project names themselves.  V7 tests green


---

Pages renamed to uk.q3c.krail from uk.co.v7


---

Fixes [271](https://github.com/davidsowerby/krail/issues/271)


---

Upgrade to Vaadin 7.3.4


---

All tests green on both UK and non-UK platform (see #272)
Explicit test still required for [271](https://github.com/davidsowerby/krail/issues/271)


---

LocaleContainer (and therefore DefaultLocaleSelector) list languages in their own locale.  Germany is therefore always Deutsch (Deutschland) regardless of the display locale of the rest of the page


---

Fixing test failures on non-UK platform


---

Fix tests for non-UK platform


---

See [273](https://github.com/davidsowerby/krail/issues/273) Re-implemented existing Translate functionality but with chaining enabled, and static translation maps defined through a PatternSource implementation


---

Removed spurious locale=defaultLocale.  Expanded javadoc


---

Explicit dependency on Vaadin Testbench added to testapp gradle build


---

Removed currentLocale.setLocale from ScopedUI.init - it confuses the Locale setting model
Exception thrown if defaultLocale is not in supportLocales


---

Locale.setDefault added to currentLocale.setLocale() see [271](https://github.com/davidsowerby/krail/issues/271)
Tested on a platform with locale=en,
requires testing on platform with locale=de


---

 Locale.setDefault(Locale.UK) added to setup of every test which uses Locale, to enable them to run on machines with non-English system settings.  See [271](https://github.com/davidsowerby/krail/issues/271)


---

V7ViewChangeEvent cancellable fixes [270](https://github.com/davidsowerby/krail/issues/270)


---

V7ViewChangeEvent contains fromState and toState.  See [270](https://github.com/davidsowerby/krail/issues/270)


---

removed eclipse files. Fixes [285](https://github.com/davidsowerby/krail/issues/285)


---

Logic added to DefaultCurrentLocale to make use of browser locale and user options.  see [271](https://github.com/davidsowerby/krail/issues/271).  Application default locale added to I18NModule


---

Fixes [261](https://github.com/davidsowerby/krail/issues/261)


---

Fixed error in I18N change cascade. see [280](https://github.com/davidsowerby/krail/issues/280), [272](https://github.com/davidsowerby/krail/issues/272)


---

Translations added fixes [281](https://github.com/davidsowerby/krail/pull/281)

fixes [197](https://github.com/davidsowerby/krail/issues/197)


---

Fixed demo and test app to use new I18NKey


---

Fixes [248](https://github.com/davidsowerby/krail/issues/248)
Fixes [274](https://github.com/davidsowerby/krail/issues/274)
TranslateBase added so that other Translate implementations only need to provide a retrievePattern() method, see [273](https://github.com/davidsowerby/krail/issues/273).


---

javadoc and removed translate2 classes


---

Logic for looking up I18NKey value moved into Translate implementation.  Simplifies I18NKey interface


---

I18NKey2 developed


---

Translate is an interface, default implementation is MapTranslate. see [274](https://github.com/davidsowerby/krail/issues/274)


---

Correctly eliminates duplicate jars in war
PageObjects used in tests.  Problem with MenuBarElement see [275](https://github.com/davidsowerby/krail/issues/275)


---

Moving from helper methods in V7TestBenchTestCase to PageObject classes.  Found a what seems to be a bug in MenuBarElement (see #275).   Hacked version V7MenuBarElement) used as temporary workaround

removed workspace.xml from git


---

Moving from helper methods in V7TestBenchTestCase to PageElement classes


---

Testbench changes: navtree allows selection by caption "path"
Added element for IntStepper.
All green


---

web app builds delete Tomcat (webapp and war) files as part of cleanTest


---

Migrated most tests to TestBench 4 elements.  The NavigationTree still needs doing.  PageObjects introduced to make the tests more modular.


---

showresults task in demo and test app build


---

Removed duplicate Jars from war


---

Vaadin 7.3.2


---

Vaadin 7.3.2


---

Backed out TestBench 4 changes
Fixed problem with inconsistent test results, 'cleantest' added to Gradle script


---

Further refinements to the V7View interface, to make it easier for user applications to control View construction and responses to navigation.


---

Improved options for URL parameter processing in V7View, by adding a prepareView() call immediately after the view construction, thus the call order is:

 prepareView()
 buildView()
 processParams()

 processParams now has the full NavigationState passed to it.


---

Correct error in demo and view modules (related to View changes)


---

V7View hierarchy made more coherent


---

Put in loop to hopefully prevent random test failure


---

Split the check on timing of getLastStopTime() - fails now and then probably when the test runs too fast for a time difference to occur.


---

Modified V7View interface.  setIds() is now init(), and is called after the View is constructed in the ViewFactory


---

Implemented Serializable


---

Standardising common Entity interface


---

Adding commit function to BeanFieldGroup_I18N


---

Made registerAnnotations methods protected so that they can be called from sub-classes


---

Renamed BeanFieldSet to BeanFieldGroup_I18N
Corrected injected parameter BeanFieldGroup_I18N, was inject implementation instead of interface


---

Switched to Gradle wrapper.  All green


---

Preparing to swicth to gradle wrapper


---

moved TestUtils to src/main instead of src/test
improved a log message


---

Updated Readme.md


---

Added async=true to GuiceFilter in web.xml

See this message in Tomcat log:

WARNING:
=================================================================
Vaadin depends on Atmosphere 2.1.2.vaadin3 but version 2.1.6 was found.
This might cause compatibility problems if push is used.
=================================================================

App loads ok, but takes a full minute or more to respond to a page change - once it gets there, it seems fine, and push works


---

Merged back from master


---

fixes [259](https://github.com/davidsowerby/krail/issues/259)


---

removing error screenshots from git

---

Clean up

---

Cleaning up git for IDEA


---

Cleaning up git for IDEA


---

Copyright profile


---

Upgraded to Vaadin 7.2.4, closes [252](https://github.com/davidsowerby/krail/issues/252)


---

Locale switching tests added, for NavTree and NavMenu.  Difference is sort order noted, see [257](https://github.com/davidsowerby/krail/issues/257)


---

All existing functional tests pass, but a couple more needed.  All unit tests green.
Closes [245](https://github.com/davidsowerby/krail/issues/245), [253](https://github.com/davidsowerby/krail/issues/253)


---

Transfer to desktop

---

Load options at start for subpage panel

---

Fixed DefaultLocaleSelector to display current locale at start up

---

locale switching fixed for breadcrumb and user status panel

---

Fixed timing of navigation component loading (was only loading on second
navigation).  Fixed nav tree, was showing expand widget for leaves.

---

Unnecessary dependencies removed

---

Unit tests green

---

UserSitemapSorters added.  UserNavigationTree updated and re-tested,
UserNavigationMenu, Breadcrumb and SubPagePanel all need updating to use
sorters. 

---

UserSitemap and MasterSitemap extracted to interfaces

---

Beofre extracting Sitemap interfaces

---

Move to laptop

---

Reworked TreeCopier to use with NavigationMenu as well - a lot of
breakages

---

Test re-written using MockUserSitemap

---

Fixing tests, LabelKey.Home changed to Home_Page

---

Separated Sitemap into MasterSitemap and UserSitemap
TreeCopier added, tested and used in UserSitemap
Improved testing using MockUserSitemap.
NavigationState maintains parameter order (was using a TreeMap which
caused parameters to sort)


---

Fixed StandardPageKey translation, and moved it to sitemap package
Added a LocaleSelector (OtherSelector and ExampleUtil will be deleted)
Translations added
UserNavigationTree respons to Locale changes


---

Corrected test - log monitor was not being closed

---

LocaleContainer added, with flag icons for the test app

---

Added a couple of tests

---

Test added
CurrentLocale takes default from VaadinSession (usually the user's
browser locale) see [90](https://github.com/davidsowerby/krail/issues/90)

---

Extract CurrentLocale to interface.
CurrentLocale.init() reads browser locale
see [197](https://github.com/davidsowerby/krail/issues/197)

---

Separated 18N value from caption and description (@I18NValue)
Provided a "catch all" annotation @I18NFlex

---

removed redundant field

---

All tests pass. Closes [150](https://github.com/davidsowerby/krail/issues/150)

---

Reworked I18N translation.  Added component specific locale option
Closes [101](https://github.com/davidsowerby/krail/issues/101) (no longer required)
See [197](https://github.com/davidsowerby/krail/issues/197), [150](https://github.com/davidsowerby/krail/issues/150), [102](https://github.com/davidsowerby/krail/issues/102)

---

Removed I18Listener

---

Remove V72, was only used for investigation
Changes to view switching fixes [224](https://github.com/davidsowerby/krail/issues/224)
Test confirm that this changeset fixes [189](https://github.com/davidsowerby/krail/issues/189)

---

Renamed module

---

removed a stray sysout
serializable needed for notifier

---

Improved implementation of ApplicationTitle to remove need for
@SuppressWarnings.
All tests green, closes [175](https://github.com/davidsowerby/krail/issues/175)
Fixes [233](https://github.com/davidsowerby/krail/issues/233) (corrected when making other fixes)

---

Upgraded to Vaadin 7.1.13, closes [242](https://github.com/davidsowerby/krail/issues/242)

---

removed fest.assert from tests, closes [210](https://github.com/davidsowerby/krail/issues/210)

---

Layout of navigation buttons corrected
vaadin push added to demo build
all tests green

---

removed stray logs

---

TestAppUI and DemoUI now sub-classes of DefaultApplicationUI.  IMproved
fix for [134](https://github.com/davidsowerby/krail/issues/134) by providing Guice configurable application title

---

re-implemented login status handling, see [189](https://github.com/davidsowerby/krail/issues/189)
standardised module naming
locale sensitive sorting added to DefaultNavigationMenu and
DefaultSubPagepanel

---

Removed existing, poor, implementation of login status handling

---

ViewFactory extracted to interface
Couple of unnecessary singleton annotations removed

---

Added VaadinSession scope, fixes [241](https://github.com/davidsowerby/krail/issues/241)

---

Tests working except for those logging in via Testbench.
Removed @UIscoped from views, and scoped in them in the module (Direct
only currently, File and Annotation still to do).  see [175](https://github.com/davidsowerby/krail/issues/175)

---

Fixed a number of tests, remove setPage() from the navigator (using
injected UI instead)

---

Tidying up while investigating session scoping issue, see [241](https://github.com/davidsowerby/krail/issues/241).
Confirmed that it is the Push mechanism which causes the issue.  Some
tests broken by the changes


---

I18N for demo page title

---

Javadoc only but fixes [134](https://github.com/davidsowerby/krail/issues/134)

---

Fixes [235](https://github.com/davidsowerby/krail/issues/235)

---

Updated README.md
Closes [166](https://github.com/davidsowerby/krail/pull/166)

---

javadoc, config property names and README.md

---

Made it possible to override ApplicationConfigurationModule

---

Added an option to allow Push to be switched of through
ApplicationConfiguration.  Registering the UI with Broadcaster moved to
separate method so that it could be overridden in a sub-class

---

Automated test added, see [168](https://github.com/davidsowerby/krail/issues/168)

---

Server Push is working, needs an automated functional test, see [168](https://github.com/davidsowerby/krail/issues/168)

---

extracted common TestBench code to separate testbench sub-project
closes [181](https://github.com/davidsowerby/krail/issues/181)
created a separate testUtils sub-project but not used for anything yet
updated README.md

---

Automated test for widgetset build and use but demo fails through with:

 Loading inherited module
'uk.co.q3c.v7.testapp.widgetset.testAppWidgetset'
      [ERROR] Unable to find
'uk/co/q3c/v7/testapp/widgetset/testAppWidgetset.gwt.xml' on your
classpath; could be a typo, or maybe you forgot to include a classpath
entry for source?
   [ERROR] Line 7: Unexpected exception while processing element
'inherits'
com.google.gwt.core.ext.UnableToCompleteException: (see previous log
entries)


---

Custom widgetset recognised, but needs automated test, see [239](https://github.com/davidsowerby/krail/issues/239)

---

More control of Service dependencies.  Closes [237](https://github.com/davidsowerby/krail/issues/237)

---

gradle, manageWidgetset returned to default of true

---

removed redundant guartz entry

---

Update README

---

Test added

---

Renaming

---

Quartz integrated as a separate project (library).  Closes [47](https://github.com/davidsowerby/krail/issues/47)

---

Jobs added to configuration via Guice, see [47](https://github.com/davidsowerby/krail/issues/47)

---

javadoc

---

Javadoc

---

Javadoc

---

TriggerListeners added, but had to use extended interface of
V7TriggerListener


---

Quartz service tested

---

Added getSection() to InheritingConfiguration

---

Improved separation of configuration of ApplicationConfiguration; needed
to ease companion library integration (Quartz in this case, see #47) 

---

Changed the loading order of ApplicationConfiguration to enable
"inherited" behaviour

---

quartz dependencies added

---

Upgrade to Vaadin 7.1.11
Shell for quartz sub-project added


---

ConfigUtils removed (no longer used).  Closes [114](https://github.com/davidsowerby/krail/issues/114)

---

ApplicationConfigurationService populates an ApplicationConfiguration
object.  Closes [234](https://github.com/davidsowerby/krail/issues/234)

---

Update README.md

---

Update README.md

---

Gradle file modified to enable UI testing (TestBench), see [188](https://github.com/davidsowerby/krail/issues/188)

Moved common tests to testapp from demo, closes [188](https://github.com/davidsowerby/krail/issues/188)
removed legacy values from StandardPageKey, rewrote
DefaultLoginExceptionHandler and DefaultLoginAttemptLog

See [181](https://github.com/davidsowerby/krail/issues/181).  Changed method of specifying dependency on test code from
another project to:

	//uses some code inherited from V7 subproject tests
	testCompile project(":V7").sourceSets.test.output

This has a quirk - it requires that the dependency (V7 in this case) has
a folder src/test/resources, and for Git to keep it, a file within it.

Reduced web.xml to minimum by using @WebListener


---

Theme set for demo

---

Removed buildView() from V7ViewBase constructor, causes problems with
subclasses
Moved setIds() into V7View, to enable future option to disable use of
Ids
Notifications page added to demo, notification buttons removed from home
page

---

Timing changes for TestBench testing on Tomcat

---

Added pause to make test more reliable
Removing surplus css file

---

Testing moved to Tomcat (as opposed to Jetty), which causes tests to
need context.  See [232](https://github.com/davidsowerby/krail/issues/232)
All tests now pass.  Closes [232](https://github.com/davidsowerby/krail/issues/232)
Notifier removed and replaced with UserNotifier

---

Deployed on Tomcat, manual tests Ok, but automated tests failing to
identify elements

---

Using DemoServlet to provide widgetset parameter;  this works on Jetty

---

Removed @V7Widgetset - injecting this does not work on Tomcat (but does
on Jetty), causing an NPE.  Seems to be an issue of timing of injection.
See [232](https://github.com/davidsowerby/krail/issues/232)

---

Renamed BaseModule BaseServletModule

---

Empty V7.ini put back into WEB-INF and .gitignore corrected

---

log a warning instead of throwing an exception if V7.ini is missing.
Defaults are always set, so exception unnecessary


---

Jetty server port changed to 8001 to make it easier to test with Tomcat

---

UserNavigationMenu added, closes [125](https://github.com/davidsowerby/krail/issues/125)
Sorted=true default for UserNavigationTree

---

removed redundant sitemap.properties from demo

---

Added UI test for notifications, closes [229](https://github.com/davidsowerby/krail/issues/229)
Added notification to V7TestBenchTestCase

---

User notifications created and unit tested, see [229](https://github.com/davidsowerby/krail/issues/229)

---

Completed SubpagesPanel, mostly by re-using the Breadcrumb.  Fixes [124](https://github.com/davidsowerby/krail/issues/124) 

---

Breadcrumb component functioning correctly, although it is not the
prettiest component.  Closes [165](https://github.com/davidsowerby/krail/issues/165)

---

@RedirectFrom annotation provides a redirect option when using
annotation method for the Sitemap build.  Closes [218](https://github.com/davidsowerby/krail/issues/218)
Tidied up the reporting for the Sitemap build, closes [222](https://github.com/davidsowerby/krail/issues/222)

---

Updated README.md

---

Custom widgetset compile and load working, all tests OK. Fixes [207](https://github.com/davidsowerby/krail/issues/207)
MessageBox addon included in Demo.

---

Widgetset compiles and app runs.  Needs to be made more configurable

---

Added a couple of checkNotNulls to the Sitemap
Added authentication failure test
Closes [221](https://github.com/davidsowerby/krail/issues/221)

---

Navigator is last to receive login status change.  Fixes [225](https://github.com/davidsowerby/krail/issues/225)
Added some browser back/forward tests.  All tests green

---

Test for authorisation failure.  Tests refactored to make login / logout
available in test case

---

Fixes [223](https://github.com/davidsowerby/krail/issues/223)

---

Sitemap allows for multiple redirects in getRedirectForxxx methods.
getRedirectForxxx methods renamed for consistency.
Fixed missing call to loadNodes() in
DefaultUserNavigationTree.loginStatusChange()

Fixed StandardPages - 'private', and therefore any of its children, was
not being displayed because it had no LabelKey.
SitemapChecker modified to ensure that a redirect target will not be
prevented from being visible by an ancestor having a missing label key

Changed 'permission' to 'role' (missed from earlier refactoring)

Changed DefaultRealm to use new page permission syntax of page:view:*

Corrected logic for loading nodes; login shown only when user not logged
in, logout never shown.  See [158](https://github.com/davidsowerby/krail/issues/158), [157](https://github.com/davidsowerby/krail/issues/157), [221](https://github.com/davidsowerby/krail/issues/221)  Testbench tests still required


---

Reverse the previous change - it was not supposed to be in the develop
branch

---

Replaced servlet and servlet mapping in web.xml with Servlet 3.0
annotation

---

Updated README.md

---

Updated README.md

---

Upgrade to Vaadin 7.1.10   Closes [219](https://github.com/davidsowerby/krail/issues/219)

---

Type in Javadoc.  The following were closed by earlier work on this
branch, but not identified as closed by commit comments:

Closes [216](https://github.com/davidsowerby/krail/issues/216), [214](https://github.com/davidsowerby/krail/issues/214), [212](https://github.com/davidsowerby/krail/issues/212), [163](https://github.com/davidsowerby/krail/issues/163), [146](https://github.com/davidsowerby/krail/issues/146)

---

Fixed the TestBench cases.  Introduced UITree as a test helper

---

Included system management pages in demo, as a Guice module.  Demo runs,
but TestBench is failing

---

Redirect loop check implemented in DefaultSitemapChecker. Closes [130](https://github.com/davidsowerby/krail/issues/130)

---

Page access control logic delegated to PageAccessController
Redirect logic corrected in UserNavigationTree
SitemapChecker extender to include page access control

---

Redirect for empty URI.
https://sites.google.com/site/q3cjava/sitemap#emptyURI

---

Fix to handle null label keys in DefaultUserNavigationtree

---

Put facility for redirects in Direct and File sitemap loaders.  Cannot
see where it would be logical to annotate redirects, so not implemented
for annotation sitemap loader, at least for now (see #218).

SitemapChecker now ignores nodes which are redirected.  

---

Corrected imports

---

Made proper use of PagePermission, so that Shiro permissions (including
wildcard) can be used to provide page authorisation based on its URI.
All current unit tests green, but more needed to verify bindings.

---

Revised Sitemap further;  now supports the same categories of user
access as Shiro (as used by the @Requires... annotations; (see #154).
This does put a little weirdness back into the file based Sitemap, but
is still better than earlier version.  PageAccessControl used to
identify the equivalent of Shiro annotations.

Still some fixes and tests to do

---

FileSitemapLoader with multiple files, tests revised for use with
load().  Report combines output for all loaded files.  SitemapChecker
added as placeholder.

---

Syntax of file based Sitemap less weird.  Public and private no longer
dependent on separate branches, closes [154](https://github.com/davidsowerby/krail/issues/154)

---

Standard pages defined in a module

---

Unit tests for Sitemap modules completed

---

Switched to using all com.google.inject annotations instead of some
javax.inject and some google.  Closes [208](https://github.com/davidsowerby/krail/issues/208)

---

Added missing unit tests (shell only)

---

Rationalised the use of modules and loaders for the Sitemap, but still
have tests failures to resolve (5 errors, 22 failures).  Also now
requires the use of com.googe.inject instead of java.inject, the former
has an 'optional' parameter, the latter does not



---

A substantial number of changes with wide ranging impact, but should
improve the clarity and logic around navigation and the use of the
Sitemap. Changes include:
-SitemapURIConverter replaced by functionality in the Sitemap
-URIFragment handler is now stateless. Navigation state is held by a
passive data instance of NavigationState
-NavigationState is used in place of a URI is most places, to remove the
need to repeatedly decode the URI
-URIViewPermission no longer needs @AssistedInject
-Sitemap no longer controls "public" and "private" through dedicated
roots - this is transferred to individual SitempaNodes to give greater
flexibility.  There is more to do to ensure that the nodes are populated
for this. Sitemap no longer has publicRoot and privateRoot.
All regressions tests pass except DefaultSitemapFileReaderTest, this
needs to be reworked along with DefaultSitemapFileReader to reflect new
approach to public/private
-V7View requires a name
-SitemapLoaders for file, annotation and direct working in principle but
need more work,  See [154](https://github.com/davidsowerby/krail/issues/154), [162](https://github.com/davidsowerby/krail/issues/162), [212](https://github.com/davidsowerby/krail/issues/212), [214](https://github.com/davidsowerby/krail/issues/214)


---

Sitemap now contains instead of extends BasicForest to protect the
Sitemap API

---

Removed some redundant V7Ini code left behind from previous commit

---

javadoc only

---

Completed unit tests for DefaultSitemapService
ServicesMonitor ensures that a failed started sets the service status
correctly.
All tests green. This completes changes for the implementation of
services, application configuration. Closes [201](https://github.com/davidsowerby/krail/issues/201), 204, [205](https://github.com/davidsowerby/krail/issues/205), [160](https://github.com/davidsowerby/krail/issues/160), [113](https://github.com/davidsowerby/krail/issues/113)
New issue [212](https://github.com/davidsowerby/krail/issues/212) added to allow direct definition of Sitemap entries

---

Changing to services based approach has fixed the test which previously
only failed under Gradle.  Fixes [156](https://github.com/davidsowerby/krail/issues/156)

---

SitemapService started by DefaultV7Navigator to ensure there is a
current VaadinService.  V7Ini no longer used.  Demo runs, all tests
green except for some unit tests to be written for
DefaultSitemapService.see [201](https://github.com/davidsowerby/krail/issues/201), [204](https://github.com/davidsowerby/krail/issues/204), [205](https://github.com/davidsowerby/krail/issues/205)

---

SitemapService added  but incomplete.  Only file based sitemap included
so far, and tests incomplete.  Currently requires the use of Injector,
which is not ideal.

---

ResourceUtils throws exception if no VaadinService running 

---

Added I18N to DefaultApplicationConfigurationService, see [204](https://github.com/davidsowerby/krail/issues/204)

---

Introduced ApplicationConfigurationService, though it is not yet in use.
It will replace V7Ini. See [204](https://github.com/davidsowerby/krail/issues/204), [205](https://github.com/davidsowerby/krail/issues/205)

---

AbstractServiceI18N added.  See [201](https://github.com/davidsowerby/krail/issues/201)

---

ServicesMonitor completed.  Moved services package out of guice package.
See [205](https://github.com/davidsowerby/krail/issues/205)

---

ServicesMonitor completed

---

Redesign of Services layer, not quite complete but major components in
place.  ServicesManager now largely passive and renamed to
ServicesMonitor.  Services can auto-start dependencies (controlled by
annotation).  Status change listeners added automatically.
AbstractService or AbstractServiceI18N the best way to create a Service.
ServicesMonitor not yet thread safe.  See [205](https://github.com/davidsowerby/krail/issues/205), [201](https://github.com/davidsowerby/krail/issues/201)

---

Introduced assertj and replaced JUnit assertions with assertj assertions. Closes [209](https://github.com/davidsowerby/krail/issues/209)


---

Tests for ServiceUtils

---

Service ids added to interface

---

Started dependency management for Services.  Jung library does not
contain cycle check for DAG, so DynamicDAG created.  Probably not the
most efficient algorithm, and testing limited.  DynamicDAG could also be
useful for [130](https://github.com/davidsowerby/krail/issues/130)

---

Moved the exclusion of NoAutoRegister annotated Services to the Listener

---

Added option to annotate a Service with NoAutoRegister - service then
requires manual registration to start it

---

Added some extra states to the Service, units tests for ServicesManager
written.  Status is now expected to be returned from the Service
implementation, as this is likely to be a more accurate reflection of
real status.  See [201](https://github.com/davidsowerby/krail/issues/201)

---

Services using Service interface, no need for annotations.  Basic test
works, with AOP code invoked, and auto-registration of services working.
The javadoc in the Service interface describes things as they will be,
but hasn't all been tested.  See [201](https://github.com/davidsowerby/krail/issues/201)


---

Moved validation of service object into the ServicesRegistry and added
check for @Service annotation.  See [201](https://github.com/davidsowerby/krail/issues/201)

---

Corrected test name

---

javadoc only


---

@Provides for ServicesRegstry added to ServicesManagerModule to control
scope of ServicesRegistry. See [201](https://github.com/davidsowerby/krail/issues/201)

---

BaseGuiceServletInjectorTest extended to included Services.  Works in
IDE but not from Gradle (as before)

Added unit test for ServiceRegistry.  Corrected logic to trap missing
start / stop annotations

---

Removed service type from ServicesRegistry.  It is never used

---

Tested added for getInjector().  Closes [200](https://github.com/davidsowerby/krail/issues/200) 

---

Changed to using com.google.inject.Provider throughout - some assignment
compatibility issues with javax equivalent

using eclipse-wtp in Gradle build (as recommended by Vaadin Gradle plug
in)

removed unused injector field from ScopedUIProvider

Service code integrated and regression tests run successfully

---

Added ApplicationViewService

---

Code copied from lelmarir lelmarir-remove_child_injector_and_services

---

Upgraded to Vaadin 7.1.8   Closes [206](https://github.com/davidsowerby/krail/issues/206)

---

Updated README.md

---

Testbench tests re-instated

---

Removed vaadin.* prefixes inside the vaadin closure of build.gradle
files.  Removed remaining test summary reports

---

Removed WebContent folder from demo, not used by Gradle

---

Git having problems with a single summary test file nested a couple of folder deep.
Ended up in a loop with Git offering to commit changes in order to switch branches
but no changes to commit.  Not worth trying to solve, removed all test results.


---

Removed test results, except test summary, updated .gitignore to store
only test summary.  Fixes [203](https://github.com/davidsowerby/krail/issues/203)


---

@Ignore TestBench tests pending licence selection

---

Added a dummy test so Git saves the test folder in the orient project

---

git ignoring widetsets

---

Test results for previous commit

---

Fixes [190](https://github.com/davidsowerby/krail/issues/190)

---

Updated README.md

---

Javadoc / comments correction only. Closes [194](https://github.com/davidsowerby/krail/issues/194)

---

removed all references to Money, fixes [193](https://github.com/davidsowerby/krail/issues/193)

---

Moved old orient persistence code into separate 'orient' sub-project,
fixes [192](https://github.com/davidsowerby/krail/issues/192)
Tidied Gradle build files, fixes [191](https://github.com/davidsowerby/krail/issues/191)

---

TranslateTest was added. (should have been in previous commit)

---

Javadoc updates to Translate
Replaced direct use of I18NKey.getValue() with use of Translate.from()
instead, which fixes [108](https://github.com/davidsowerby/krail/issues/108).
removed an I18N test which was doing nothing.


---

Javadoc update only

---

Moved sitemap classes to navigate.sitemap package
Corrected sitempa.properties for demo

---

DemoLabelKeys renamed DemoLabelKey to be consistent

---

Update Readme.md

---

Upgraded to Vaadin 7.1.5

---

Test results from merge of login branch

---

Test reports should have been with previous commit

---

Improvements to testing and test support.
Tests removed (@Ignore) for views project

---

Abstracted out some test details for maintainability

---

Login functionality working using manual merge of [166](https://github.com/davidsowerby/krail/pull/166) and the lelmarir
branch.

The presentation of current login status through the ui also now
works, although multi-tab operation does not refresh until a client
request is made (this is a standard Vaadin problem which could be fixed
using server push or Refresher)

Functional test automation partially done, but multi-tab is still
manually tested

---

Previous commit comment was wrong.  The last bit should read:

Authentication seems to work correctly but there is still an issue with
reflecting the current login status via the user interface, see [182](https://github.com/davidsowerby/krail/issues/182)

---

Introduced use of VaadinSession to retain current Subject; modified
V7SecurityManager, DefaultShiroWebModule to be no longer web based.
Introduced VaadinSessionManager.  Fixes [180](https://github.com/davidsowerby/krail/issues/180)

Authentication seems to work correctly but there is still an issue with
reflecting the current login status via the user interface, see [182](https://github.com/davidsowerby/krail/issues/182)


---

All unit tests green, TestBench login test still to be written, although
login seems to work

---

login works, but there are a couple of test failures from changing
security setup

---

Added VaadinSessionManager.  Loads app but fails with "cookies not
enabled" error

---

V7SecurityManager and SubjectProvider modified to use VaadinSession to
hold current Subject.  Login fails, with a "Not an HTTP Session"
exception

---

Moved SubjectProvider to shiro package, fixes [171](https://github.com/davidsowerby/krail/issues/171)

---

Update README.md

Status update

---

Moved cross-project dependencies to the sub-project build.gradle files;
this seems more maintainable than putting them in the root project
build.gradle

Added dependency on V7 test classes to demo build.gradle

All tests now run & pass from Gradle

---

Fixed test

---

Simple navigation test using TestBench

---

Bit of extra debug code

---

Fixes [179](https://github.com/davidsowerby/krail/issues/179)

---

Missed the properties an web.xml file during renaming

---

renamed demo and test app root packages

---

Moved views (except for standard view implementations and interfaces)
into the views sub-project

---

DemoUI uses navigation components directly instead of via a view.
'views' sub-project added, but with nothing useful in it
Default standard views have a bit more meaning, and have
UserNavigationTree removed (see #177)

---

ScopedUI was assuming that display panel was in the first layer of
components, but may not be

---

prevent loop in navigator caused by UserNavigationtree responding to URI
changes

---

UserNavigationTree responds to navigation state changes.  UIScoped removed from components, see [178](https://github.com/davidsowerby/krail/issues/178)


---

Test written to ensure that all V7View implementations are UIScoped, and
that @Inject  annotations are javax not Google.  See [92](https://github.com/davidsowerby/krail/issues/92)

---

remove Eclipse generated files and standardise gitignore


---

More cleaning up of Eclipse settings

---

Added TestBench test stub

---

removing Eclipse settings from Git

---

Removing generated Eclipse file from demo

---

Multi-project build includes testApp (doesn't do anything yet), renames
V7Demo to demo. Closes [173](https://github.com/davidsowerby/krail/issues/173)

---

Fixed NPE when calling ErrorView
Removed setTheme from DemoUI - display does not work with it set, see
[174](https://github.com/davidsowerby/krail/issues/174)

---

See#173. Multi-project Gradle build incorporates Gradle-Vaadin plugin
with Vaadin version at root level.  Demo not working correctly, believe
this may be a Theme issue

---

Root project gradle files added to Git

---

See [173](https://github.com/davidsowerby/krail/issues/173).  Gradle multi project build working with V7 and V7Demo in
single repo.  All unit tests green except one deliberate failure in
V7Demo.

---

Multi-project build working, without impacting existing clones / forks,
unless someone has cloned the demo.  Demo is now part of the V7 repo.
"Gradle test" also works, with one deliberate failure in the demo.  See
[173](https://github.com/davidsowerby/krail/issues/173)

---

Test reports


---

DefaultBreadcrumb was missing injection annotations.  Tests all green


---

added bindings for "application view" components, and
DefaultComponentModule to hold them, see [92](https://github.com/davidsowerby/krail/issues/92) 

---

Change the use of AbstractComponent to Component in layouts.
AbstractComponent only needed for setImmediate
Started to build ApplicationView1.
See [92](https://github.com/davidsowerby/krail/issues/92)

---

ApplicationViewLayout unit tested, but there is an outstanding issue
with all the layouts.  Splits require that sizing of contained
components change (fixed if not split, 100% if split).  That
functionality is missing, and will require size values to be retained
outside the component, see [92](https://github.com/davidsowerby/krail/issues/92)


---

Reverted to JUnit asserts, see [170](https://github.com/davidsowerby/krail/issues/170)


---

Changing machine

---

ApplicationViewLayout1 added, but not tested, see [92](https://github.com/davidsowerby/krail/issues/92)
buildUI and getUiComponent renamed, closes [169](https://github.com/davidsowerby/krail/issues/169) 

---

Test results - should have been with previous commit

---

Removed setComponent method, and any references to changing a layout -
not sure this functionality needed, but ticketed on [167](https://github.com/davidsowerby/krail/issues/167).  See [92](https://github.com/davidsowerby/krail/issues/92)

---

HorizontalViewLayout added

---

ViewConfig reworked for a better syntax.  Config passed from
ViewBaseWithLayout to contained ViewLayout.  All green except change
layout

---

Moving to another machine

---

Improved split handling; invalid split are ignored but do not raise
exceptions - this allows switching layouts, see [92](https://github.com/davidsowerby/krail/issues/92)

---

Improved logic for creating Vertical (and Horizontal soon) view layout,
reducing nesting to a minimum, see [92](https://github.com/davidsowerby/krail/issues/92)

---

build populations added

---

Panels now laid out efficiently (minimising nesting) for
VerticalViewLayout, see [92](https://github.com/davidsowerby/krail/issues/92), still need to allocate supplied components

---

VerticalViewLayout works to a point, but is nesting split panels deeper
than it should.  See [92](https://github.com/davidsowerby/krail/issues/92)

---

Renamed I18NValue to Translate
Structuring views with ViewLayout and ViewConfig; provided some
syntactical structure for defining Views (using ComponentWrapper).
Incomplete - mechanics of assembling layout still to do

---

Test results for previous commit

---

ErrorView displays stack trace.  Closes [164](https://github.com/davidsowerby/krail/issues/164)

---

Rename TestLabelKeys to TestLabelKey

---

Tidied up I18N keys and values for consistency.  Introduced Notifier to
simplify use of Vaadin notifications with I18N.  Replaced a couple of
JMockit tests with Mockito

---

Renamed all enum <...>keys classes to <...>key

---

I18NKeys renamed I18NKey to be consistent with other enums

---

Invalid URI entry is now handled using an exception and exception
handler (InvalidURIExceptionHandler) in keeping with Shiro exception
handling.

I18NValue added but not yet tested

---

Invalid URI entry is now handled using an exception and exception
handler (InvalidURIExceptionHandler) in keeping with Shiro exception
handling.

I18NValue added but not yet tested

---

Option naxLevel added to UserNavigationTree. Closes [127](https://github.com/davidsowerby/krail/issues/127)

---

Update README.md

---

Update README.md

---

Merge branch 'develop'

---

These should have been with previous commit

---

UserNavigationTree sorts by Collation or insertion order.  Closes [133](https://github.com/davidsowerby/krail/issues/133)

---

Added user option 'sorted ' to UserNavigationTree, see [133](https://github.com/davidsowerby/krail/issues/133). Added
boolean type to UserOption 

---

Collation key and locale added to SitemapNode to enable locale-sensitive
sorting when presenting the Sitemap to users through components like the
UserNavigationTree.  This also required a change of module order in the
Guice injector creation, as there is now an earlier dependency on
I18NTranslator. See [133](https://github.com/davidsowerby/krail/issues/133)

---

Collation key and locale added to SitemapNode to enable locale-sensitive
sorting when presenting the Sitemap to users through components like the
UserNavigationTree.  This also required a change of module order in the
Guice injector creation, as there is now an earlier dependency on
I18NTranslator

---

Additional test step

---

Added tests

---

Test added for unauthorised page access

---

Merge branch 'develop'

---

Fixed broken test.  Closes [159](https://github.com/davidsowerby/krail/issues/159)

---

Completed [65](https://github.com/davidsowerby/krail/issues/65).  Changes to enable path based authorisation. Closes [65](https://github.com/davidsowerby/krail/issues/65)

---

Completed [65](https://github.com/davidsowerby/krail/issues/65).  Changes to enable path based authorisation

---

Removed UIScope from StrictURIHandler - this is a utility class and
should not be shared

---

removed unnecessary @Override in SitemapProvider interface.  Checked
that it had no impact on [156](https://github.com/davidsowerby/krail/issues/156)

---

Sitemap to provider mapping re-instated, and the test which fails under
Gradle excluded from Gradle test.  JUnit tests all green except 3 known
incomplete.  Demo app is OK.

---

Tests successful (apart from 3 incomplete tests); app runs but does not
populate the UserNavigationTree

---

added some debug statements, no code changes

---

made BaseGucieInjectorTest potentially more useful but it still fails
under Gradle.  Other test failures are just incomplete.  Runs demo on
server

---

Updated tests.  2 BaseGuiceServletInjector tests fail when run under
Gradle, though are OK when run directly from JUnit.  Other failing tests
are incomplete

---

Updated test

---

Navigation tests work with all pages public (logic is now in Navigator
to check for permissions, but all pages are temporarily deemed to be
public)

---

Context aware UserNavigationTree really is working correctly now. Closes
[143](https://github.com/davidsowerby/krail/issues/143)

---

Test results

---

Context aware not working correctly.  See [143](https://github.com/davidsowerby/krail/issues/143)

---

Corrected imports of Guava.  Made URIPermissionsFactory and interface -
Guice AssistedInject requires it that way.

Two tests known to fail, a further two fail under Gradle test.

---

UserNavigationTree only shows pages for which user has view permissions.
Closes [143](https://github.com/davidsowerby/krail/issues/143)

---

Javadoc only

---

Changes to the DefaultRealm implementation to support path based
authorisation. See [65](https://github.com/davidsowerby/krail/issues/65)

Javadoc updates to LoginAttemptLog

---

javadoc

---

Extended options to include map and list

---

Introduced user options, with initial default, volatile storage
implementation

---

Previous commit closes [148](https://github.com/davidsowerby/krail/issues/148)

---

logout page excluded from display in UserNavigationTree

---

Test results for previous commit

---

Uses a Provider for the Shiro Subject, to keep closer to a DI paradigm

---

Switch to javax.validation 1.0.0GA as needed by GWT.  Closes [149](https://github.com/davidsowerby/krail/issues/149)
Test results (generated by Gradle) added

---

INclude test report in Git commit

---

Fixed tests to run from Gradle.  Cause of difference is use of Guice in
test cases, where Guice creation order is not specific, it may vary
between IDE run of tests and Gradle run of tests.

---

Better isolation in DefaultV7NavigatorTest, resolves test failures using
Gradle.  One test still failing in UIScopeTest

---

Tests were failing because a non-standard folder structure used.
Changed test/main/java to src/test/java
Easier to change now than later.  Tests now run, but UIScopeTest and
DefaultV7NavigatorTest fail under Gradle but not when run directly from
the IDE.

---

Gradle loads dependencies, but does not seem to run tests

---

Gradle build file added, but not picking up test dependencies

---

Another tweak to the DefaultViewBase layout

---

Tweaked the layout of DefaultViewBase

---

Improved the DefaultErrorView.  Causes changes to constructors in other
views as it now inherits from DefaultViewBase and needs the navigator

---

Upgrade to Vaadin 7.1.0.  There was a change to the Converter interface,
and the introduction of the LocaleService which required some changes.
Closes [147](https://github.com/davidsowerby/krail/issues/147)

---

Default views using UserNavigationTree, and a simple display of their
own name

---

Added several methods to BaseGuiceServletInjector to enable sub-classing
of modules.  Closes [137](https://github.com/davidsowerby/krail/issues/137) (this commit addresses all 3 points on that
ticket)

---

Corrections and amendments made to Sitemap processing; some processing
broken out of the SitemapProvider implementation.  All JUnit tests
green, demo compiles and runs (though this is a new demo with very
little functionality now)

---

temporary commit to switch to another branch

---

URITracker utility added

---

Added facility to modify the location of standard pages. Closes [142](https://github.com/davidsowerby/krail/issues/142).
Closes [141](https://github.com/davidsowerby/krail/issues/141)

---

moved key to name transformation to utility class so it can be re-used. 

---

Transfer to desktop

---

Changed public - secure defaults to be public - private. (Secure
suggests something more technical).  Changes made in Java source,
property files and documentation.

Enabled change of systemAccountRoot, publicRoot and privateRoot

Closes [145](https://github.com/davidsowerby/krail/issues/145) Closes [138](https://github.com/davidsowerby/krail/issues/138)

---

Standardised on use of URI not URL.
Added hasUri() to Sitemap

---

Added new properties and sections to sitemap.properties.  
Sitemap processing logic revised to reflect new file structure, and give
better choices to developer. Fixes [140](https://github.com/davidsowerby/krail/issues/140), fixes [141](https://github.com/davidsowerby/krail/issues/141), fixes [139](https://github.com/davidsowerby/krail/issues/139)
Default standard page implementations created but still need
development, see [138](https://github.com/davidsowerby/krail/issues/138)
All current Junit tests green
Standard page re-mapping still to be developed and tested

---

Sitemap processing revised to enable better option selection, better
control for the developer.  Still has 5 tests failing

---

Navigator injected into VerticalViewBase instead of pulling from event.

---

checkRedirects modified to remove unnecessary URI reconstruction when a
page is not redirected
javadoc update

---

Removed testng Lists import and used new ArrayList<>()

---

corrected behaviour of Sitemap.getRedirectFor(), now returns original
page if no redirect found

---

removed redundant warning

---

removed widgetset descriptor

---

removed WebContent folder.  Moved orient.custom package to demo

---

removed Tomcat and EAR libraries

---

standardised use of apache commons.lang to commons.lang3

---

Added ini parameter to BaseGuiceServletInjector.addAppModules. This is
to allow application modules to use ini parameters

---

Accommodate more flexible test harness for UI instances

---

OrientDb related classes moved to Demo project. All green

---

Replaced some google.gwt  classes with same from google.common, removes
a dependency

---

Test fixed - all green

---

Separated demo code, one test failure remains in V7 library tests,
compile errors in demo code

---

Slowly extracting the demo, still a lot of compile errors

---

Import was incorrect DateTime type

---

Returns child injector as it should - was previously returning the
parent injector

---

Breadcrumb and UserNavigationTree updated, see [122](https://github.com/davidsowerby/krail/issues/122), see [123](https://github.com/davidsowerby/krail/issues/123)

---

Improved testing

---

Documentation.  Extra output from console test


---

UserNavigationTree has UIScope
I18NTest fixed - null can be returned

---

Error in resource bundle call

---

Standardised on mixed case enums constants for I18N.  Modified
TextReaderSitemapProvider to ensure there is an enum for intermediate
pages (where a step in the tree is not defined) 

---

Breadcrumb added, closes [123](https://github.com/davidsowerby/krail/issues/123)

---

SitemapURIConverter added to alloww use of URIFragmentHandler without
introducing dependency.  Breadcrumb added. SitemapURIConverter and
Breadcrumb untested

---

Refactoring - renaming components package to component

---

UserNavigationTree fires v&Navigator when selection made. Closes [128](https://github.com/davidsowerby/krail/issues/128)

---

UserNavigationTree added, closes [122](https://github.com/davidsowerby/krail/issues/122)
Refactored anything with SiteMap in the name to Sitemap, for
consistency.

---

Typo in method name.  Closes [118](https://github.com/davidsowerby/krail/issues/118)

---

Tidied up comments

---

Upgrade to Vaadin 7.0.5.  Fixes [120](https://github.com/davidsowerby/krail/issues/120)

---

Changed to OreintDb 1.3.0 (from 1.4.0-SNAPSHOT) to remove a class cast
exception from javaassist. This was caused by having two versions of
javaassist present

---

redirection completed, all green

---

Fixed module loading.  Sitemap loading correctly, redirection still to
implement.  All other tests green

---

Test corrected to use new sitemap structure

---

Sitemap reader, testing method changed to modify properties file
dynamically.  Redirection tests still to do

---

append method added to SiteMap

---

redirects introduced

---

Standard pages moved into SiteMap, but not yet removed from V7Ini

---

src property corrected in build.properties, see [116](https://github.com/davidsowerby/krail/issues/116)

---

Text file based site map reader implemented and tested. All green

---

BasicTree renamed BasicForest.  text() and toString() method modified to
reflect forest rather than tree.

---

Split V7ViewModule into StandardViewModule and ApplicationViewModule.
Green except for unwritten site map reader tests

---

Re-introduced site map functionality.  
All green except as yet unwritten tests in TextReaderSiteMapTest

---

DemoLabel changed to Vaadin 7.0.3

---

BasicTree added

---

Added the implementation of a V7DefaultConverterFactory to use Joda
DateTime and Money converters.  UI constructor modified (with
consequent ripple to sub-class constructors).  Also now requires use of
VaadinSession in UItestBase, which in turn requires mocking of connector
ids

---

Introduced Joda Money, icnluding converts for OrientDB and for Vaadin
presentation.  Started basic View templates

---

HeaderBar and FooterBar moved to the demo

---

Removed "baseUri" from Guice named parameters.  It is only used in UI
tests and is better defined in UITestBase

---

Added test for incorrectly configured UI (missing inclusion of view
display panel)

---

Moved more of the View control logic into ScopedUI from BasicUI.  Should
simplify creation of new UI s

---

Made V7ViewModule abstract

---

Use sub-classing of GuiceServletInjector

---

DemoUIProvider moved out of the V7UIModule. V7UIModule now has an
abstract method

---

Somehow TestV7IniProvider was being used

---

Improved separation of Guice modules between base code and app code

---

Merge remote-tracking branch 'origin/master'

---

removed surplus test

---

bval guice extension added to Ivy

---

I18N descriptions also checked

---

FieldSet works with I18N, single level (not nested) properties

---

Validation API added to Ivy

---

Javadoc updates

---

Update README.md

---

Update README.md

---

Renamed 'interpreter' to 'translator' for consistency

---

Handles multiple I18N annotations.  Closes [98](https://github.com/davidsowerby/krail/issues/98)

---

Refactoring - moved MessgaeFormat and A

---

Removed redundant code

---

Fixed test

---

I18N sub-items to implement I18NListener.  Closes [95](https://github.com/davidsowerby/krail/issues/95)

---

Changed references in I18NInterpreter to use the I18NKeys interface,
allowing use of any keys which implement that interface


---

I18N for table columns, see [10](https://github.com/davidsowerby/krail/issues/10), closes [94](https://github.com/davidsowerby/krail/issues/94)

---

Test added.  Ini is populated in UITestBase

---

More test coverage

---

Test added

---

Testing improved, some redundant code removed

---

Tests added

---

Simplified test using JMockit injection

---

Tests added

---

Even more improved UI tests

---

Improved structure of UI test setup

---

Use V7IniProvider to ensure loading of ini file.  Closes [96](https://github.com/davidsowerby/krail/issues/96)

---

Used JMockit to test calls to static methods, but test could still be
improved see [96](https://github.com/davidsowerby/krail/issues/96)

---

Added GuiceServletInjectorTest.  Works with 2 of 3 test methods, but
cannot mock static method with Mockito for the other

---

Merge branch 'develop'

---

Merge branch 'exceedlogins' into develop

Conflicts:
	V7/src/main/java/uk/co/q3c/v7/base/navigate/V7Ini.java
	V7/test/main/java/uk/co/q3c/v7/base/navigate/V7IniTest.java
	V7/test/main/java/uk/co/q3c/v7/demo/view/DemoViewModuleTest.java


---

Merge branch 'develop'

---

Added Guice scope to CurrentLocale. See [10](https://github.com/davidsowerby/krail/issues/10)

---

I18N for basic Vaadin components provided through annotations.  Tables
and composite components still to be done


---

I18NInterpreter works with Caption and Description keys

---

Javadoc correction

---

Update README.md

---

removed some stray System.out.println

---

Created MessageFormat as a replacement for the Java standard version
with its strange handling of single quotes 

---

Basics of I18N in place see [10](https://github.com/davidsowerby/krail/issues/10)

---

duplicate orientdb-core in ivy.xml (but one was an older version)

---

Started the i18N task.

---

Updated to OrientDB 1.4.0-SNAPSHOT to overcome deployment issue for
demo.  See also
https://groups.google.com/forum/?fromgroups=#!topic/orient-database/dfGjSMY7QGU


---

Closes [88](https://github.com/davidsowerby/krail/issues/88)

---

changed default demo logging db path

---

Added test for creation of database if not extant

---

Demo logging complete, closes [67](https://github.com/davidsowerby/krail/issues/67).
Persistence working using OrientDb closes [34](https://github.com/davidsowerby/krail/issues/34)

---

Improved login form layout

---

Corrected fragment handling during refresh, and start up

---

Corrected message for authorisation button

---

corrected navigation inconsistency in page refresh

---

Home page 'Enter' button centred

---

Monitoring in place but not checked for persistence.  Home page more
informative

---

ConfigUtil added

---

Removed temporary checks

---

Db settings loaded from ini file and injected via Guice.
Save method added to V7Ini

---

logging of access to demo implemented, but database is still hardocded
and in memory.  see [67](https://github.com/davidsowerby/krail/issues/67), [34](https://github.com/davidsowerby/krail/issues/34)

---

Refactoring

---

DAO test structure is more generic.  findAll() added to DAOBase

---

OrientDb added, with skeleton DAO, custom entity serialisation for
Locale and DateTime.  Start of DemoUsage implemented, see [67](https://github.com/davidsowerby/krail/issues/67)

---

Using a Guice provider to replace SecurityUtils.getSecurityManager(). 
Closes [80](https://github.com/davidsowerby/krail/issues/80)

---

Fixed the test, closes [79](https://github.com/davidsowerby/krail/issues/79)

---

Tidied the class.simpleName() used to display current view name

---

Beta 11 had a style bug.  Fixed in RC2

---

Updated to RC2.  Closes [78](https://github.com/davidsowerby/krail/issues/78)

---

Closes [76](https://github.com/davidsowerby/krail/issues/76)

---

Test for View mapping for all standard pages. Closes [74](https://github.com/davidsowerby/krail/issues/74)

---

Test for View mapping for all standard pages

---

Default login behaviour and Standard pages implemented.  All green

---

transfer to desktop

---

transferring to laptop

---

Application config amended for V7SecurityManager

---

V7SecurityManagerTest green

---

Further changes to test base to support mocked http session

---

Started implementing V7SecurityManager. shiroIntegrationTestBase
modified to accommodate

---

Navigator tests working except for account requests and listeners. 
Dedicated login logout seems unnecessary, and would have to be
replicated for each of the account requests

---

Move the common V7View elements from navigate package to view package 

---

Some careless refactoring had duplicated a lot of the common View
classes.

---

checkpoint

---

Checkpoint

---

Rewrote DefaultRealm. Closes [72](https://github.com/davidsowerby/krail/issues/72).  Closes [61](https://github.com/davidsowerby/krail/issues/61)

---

Renamed DemoShiroWebModule DefaultShiroWebModule
Renamed DemoRealm DefaultRealm
Corrected scope of DefaultShiroWebModule and V7ShiroVaadinModule

Moved DefaultShiroWebModule and V7ShiroVaadinModule and DefaultRealm to
base package


---

Moved HeaderBar & FooterBar to base package

---

Removed unnecessary dependencies from StrictURIHandlerTest.  All green.

---

Refactored test packages to reflect the structure of the app

---

Removed TestModule, it was not doing anything

---

Provided integrated Shiro test base classes.  All tests green. See [61](https://github.com/davidsowerby/krail/issues/61). 
Modules re-organised closes [55](https://github.com/davidsowerby/krail/issues/55)

---

Corrected all tests except loginTest to use newly factored Shiro modules

---

Factored out surplus Shiro modules.  Some text fixtures need fixing. 
StrictURIHandlerTest is an example of a working test

---

Moved some of the View classes

---

LogoutView now bound properly

---

More module re-organisation.  LogoutView needs putting in the right
place

---

Closes [55](https://github.com/davidsowerby/krail/issues/55)

---

UIModule created, bindings reallocated see [62](https://github.com/davidsowerby/krail/issues/62)

---

V7ShiroModule set up for defaults see [62](https://github.com/davidsowerby/krail/issues/62)

---

Improved the logic in UIScope, and also UITestBase. Closes [54](https://github.com/davidsowerby/krail/issues/54) and [64](https://github.com/davidsowerby/krail/issues/64)

---

UI Test structure improved. UIScope no longer allows null entries, but
UIScope test still failing (see #64).

See [54](https://github.com/davidsowerby/krail/issues/54) and [61](https://github.com/davidsowerby/krail/issues/61)

---

Corrected urls on demo buttons

---

Changed UIScope cache to TreeMap to reject nulls.  UIScope test still
fails, but only when run within suite. Seems there is a test setup
problem, as there do not appear to be any problems when running the app.
See [64](https://github.com/davidsowerby/krail/issues/64)

---

Should have been with last commit

---

login logout functionality working, though too closely couple (see
ticket [63](https://github.com/davidsowerby/krail/issues/63) for that). Closes [46](https://github.com/davidsowerby/krail/issues/46)

UI tests were fixed in last build closes [54](https://github.com/davidsowerby/krail/issues/54)



---

Authenticated method had a stray (debug) exception thrown

---

All current unit tests green again, see [61](https://github.com/davidsowerby/krail/issues/61)

---

Missing modules added, but SecurityManager not set up for testing. See
[61](https://github.com/davidsowerby/krail/issues/61)

---

Application title clearer

---

Cosmetic changes

---

Basic authentication and authorisation checks working with Shiro
annotations, using DefaultV7ErrorHandler.  Closes [57](https://github.com/davidsowerby/krail/issues/57) closes [59](https://github.com/davidsowerby/krail/issues/59) see [37](https://github.com/davidsowerby/krail/issues/37)

---

A bit of refactoring, because Guice was not seeing Authentication and
Authorisation bindings.  See [37](https://github.com/davidsowerby/krail/issues/37)

---

Authorisation with annotations working, with exceptions captured and
notified to the user.  Closes [57](https://github.com/davidsowerby/krail/issues/57).  See [37](https://github.com/davidsowerby/krail/issues/37)

---

Shiro works with annotations, but no progress on url based "page"
security.

---

Added Apache licence text to some classes
Previous commit log was wrong - there is no loss of Shiro Security
Manager


---

Trying to tidy up but Shiro now not seeing SecurityManager

---

Moved the ShiroWebModule to demo where it should be

---

Corrected version of Mycila library, and added mycila-mockito

---

Beta11 stopped some styles from working

---

refactoring and documentation

---

refactoring again

---

injected UI provider

---

a bit more refactoring

---

BaseFilter removed - redundant how injector created in context listener

---

Major refactoring, closes [52](https://github.com/davidsowerby/krail/issues/52)

---

User login hardcoded into ScopedUI, but forms the basis of a user
login.  See [37](https://github.com/davidsowerby/krail/issues/37), [46](https://github.com/davidsowerby/krail/issues/46)

---

Some refactoring.
Fixed lack of shiro Security Manager, see [37](https://github.com/davidsowerby/krail/issues/37), but getting
"SubjectContext argument is not an HTTP-aware instance" when accessing a
Subject

---

ShiroAopModule added see [37](https://github.com/davidsowerby/krail/issues/37)

---

Shiro wiring done and app runs OK.  Shiro functionality not tested at
all. See [37](https://github.com/davidsowerby/krail/issues/37)

---

Moves the injector creation to a context listener, instead of a filter. 
Believe this is the recommended method, although it means introducing a
serialisation failure as an injector cannot be serialised

---

Reworked UIScope.  Closes [18](https://github.com/davidsowerby/krail/issues/18), but tests not as good as I would like. 
See [51](https://github.com/davidsowerby/krail/issues/51)


---

Corrected a couple of tests .. useBang was not correctly set.

---

Documentation

---

Shiro Ivy entries added, see [34](https://github.com/davidsowerby/krail/issues/34)

---

Added thread scope,in preparation for persistence mainly. See [34](https://github.com/davidsowerby/krail/issues/34)

---

chameleon styles broken in beta 11 closed [45](https://github.com/davidsowerby/krail/issues/45)

---

For some reason these changed when cloned to Windows laptop

---

Fixed the tests.  There was a change to the location parameter in
VaadinRequest.  Previously it was "loc" - it is now "v-loc"

---

upgraded to Vaadin beta11. Had to change Chameleon button style, posted
on Vaadin forum:

https://vaadin.com/en_GB/forum/-/message_boards/view_message/2262806

Tests fail with a Guice provisioning error, but that may have been the
case in beta10

---

Closes [43](https://github.com/davidsowerby/krail/issues/43)

---

Refactoring

---

Removes the use of injector for UI creation, but still needed for
UIScope in ScopedUIProvider. See [18](https://github.com/davidsowerby/krail/issues/18)

---

Removes the injector from creation of views.  Solves part of the
problem, see [18](https://github.com/davidsowerby/krail/issues/18)

---

Closes [41](https://github.com/davidsowerby/krail/issues/41)

---

Changes colour with view closes [40](https://github.com/davidsowerby/krail/issues/40)

---

INjected navigator complete, closes [31](https://github.com/davidsowerby/krail/issues/31)

---

Navigator logic re-written using injection.  Fails when parameters
passed but otherwise functional.  See [31](https://github.com/davidsowerby/krail/issues/31).  Closes [19](https://github.com/davidsowerby/krail/issues/19)

---

refactoring

---

No compile errors - but a lot more changes than I anticipated.  See [31](https://github.com/davidsowerby/krail/issues/31),
[19](https://github.com/davidsowerby/krail/issues/19)

---

closes [23](https://github.com/davidsowerby/krail/issues/23), widgetset moved and tested

---

Widgetset moved, see [23](https://github.com/davidsowerby/krail/issues/23)

---

This really closes [30](https://github.com/davidsowerby/krail/issues/30). Test fixed

---

Closes [30](https://github.com/davidsowerby/krail/issues/30)

---

Sidebar appears correctly when BasicProvider.select is set.

---

Logo added. Closes [33](https://github.com/davidsowerby/krail/issues/33)

---

Uses message area in FooterBar. Closes [27](https://github.com/davidsowerby/krail/issues/27)

---

Commented out invalid test, see [26](https://github.com/davidsowerby/krail/issues/26)

---

Cosmetic changes and restructured the views

---

Made StrictURIDecoder serializable

---

ErrorView added, closes [20](https://github.com/davidsowerby/krail/issues/20)

---

A mechanism to remove UIScope cache entries when a UI is detached has
been added.  However, this cannot be tested, as it is not clear when the
detach() method is called.  See [26](https://github.com/davidsowerby/krail/issues/26). Closes [24](https://github.com/davidsowerby/krail/issues/24)

---

Updated to Vaadin beta10, nothing broke.  Closes [25](https://github.com/davidsowerby/krail/issues/25)

---

UIscope working, but still needs to clean up properly.  Cache entry is
not released when UI closes. See [24](https://github.com/davidsowerby/krail/issues/24)

---

UIScope test fails

---

Guice scope for UI created, seems to work but not properly tested. See
[24](https://github.com/davidsowerby/krail/issues/24)

---

Files copied across from old project

---

ViewBase created to extract params from URI.  Closes [22](https://github.com/davidsowerby/krail/issues/22)

---

Added the chameleon theme, but now need to use it properly.  See [17](https://github.com/davidsowerby/krail/issues/17)

---

Separated SiteMap closes [21](https://github.com/davidsowerby/krail/issues/21)

---

Closes [12](https://github.com/davidsowerby/krail/issues/12)

---

Added page parameter handling. Closes [7](https://github.com/davidsowerby/krail/issues/7)
Improved testing

---

logging added, with each output level going to a different file.  Closes
[9](https://github.com/davidsowerby/krail/issues/9)

---

Extracted FooterBar and injected it. Closes [13](https://github.com/davidsowerby/krail/issues/13)

---

Using string constants for @Named injections
Extracted HeaderBar and injected into BasicUI, see [13](https://github.com/davidsowerby/krail/issues/13)

---

Added page testing closes [14](https://github.com/davidsowerby/krail/issues/14), closes [8](https://github.com/davidsowerby/krail/issues/8)
Some restructure of UI and Views, but header and footer still need
proper Guice design. see [13](https://github.com/davidsowerby/krail/issues/13)


---

Closes [11](https://github.com/davidsowerby/krail/issues/11), although BasicServlet cannot be changed to constructor
inject.  Servlet container requires a no-args public constructor

---

Views created by Guice, but still needs some tidying up.  See [8](https://github.com/davidsowerby/krail/issues/8)

---

View switching into central panel working, though not yet using Guice

---

uriFragment handled

---

Works with beta9
Removed redundant V7UI

---

Guice injection with JUnit closes [3](https://github.com/davidsowerby/krail/issues/3)
Test folder added test/main/java see [2](https://github.com/davidsowerby/krail/issues/2)

---

Guice dependencies added to Ivy
Build and widgetsets dropped from Git

---

removed widgetset from Git

---

gradle file added but not used

---

Source folder moved to src/main/java, see [2](https://github.com/davidsowerby/krail/issues/2)

---

Source folder moved to src/main/java see [2](https://github.com/davidsowerby/krail/issues/2)

---

Guice working

---

Initial commit


---
---
