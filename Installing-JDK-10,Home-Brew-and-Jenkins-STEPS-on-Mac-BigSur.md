Installing java on macos Big Sur

https://docs.oracle.com/javase/10/install/installation-jdk-and-jre-macos.htm#JSJIG-GUID-2FE451B0-9572-4E38-A1A5-568B77B146DE
Jenkins
admin

5dd11d52e5f74758b7f89dc9b1a6d31a


Sample commands:
Install the latest LTS version: brew install jenkins-lts
Install a specific LTS version: brew install jenkins-lts@YOUR_VERSION
Start the Jenkins service: brew services start jenkins-lts
Restart the Jenkins service: brew services restart jenkins-lts
Update the Jenkins version: brew upgrade jenkins-lts


Installing Homebrew and Jenkins on Mac BigSur


Last login: Tue Feb  2 20:17:58 on ttys000

The default interactive shell is now zsh.
To update your account to use zsh, please run `chsh -s /bin/zsh`.
For more details, please visit https://support.apple.com/kb/HT208050.
(base) SriGanesh:~ ganeshbalaji$ java --version
java 11.0.10 2021-01-19 LTS
Java(TM) SE Runtime Environment 18.9 (build 11.0.10+8-LTS-162)
Java HotSpot(TM) 64-Bit Server VM 18.9 (build 11.0.10+8-LTS-162, mixed mode)
(base) SriGanesh:~ ganeshbalaji$ brew install jenkins-lts
Error: 
  homebrew-core is a shallow clone.
  homebrew-cask is a shallow clone.
To `brew update`, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
These commands may take a few minutes to run due to the large size of the repositories.
This restriction has been made on GitHub's request because updating shallow
clones is an extremely expensive operation due to the tree layout and traffic of
Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you
automatically to avoid repeatedly performing an expensive unshallow operation in
CI systems (which should instead be fixed to not use shallow clones). Sorry for
the inconvenience!
Error: jenkins-lts: Unsupported special dependency :java
(base) SriGanesh:~ ganeshbalaji$ brew update
Error: 
  homebrew-core is a shallow clone.
  homebrew-cask is a shallow clone.
To `brew update`, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
These commands may take a few minutes to run due to the large size of the repositories.
This restriction has been made on GitHub's request because updating shallow
clones is an extremely expensive operation due to the tree layout and traffic of
Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you
automatically to avoid repeatedly performing an expensive unshallow operation in
CI systems (which should instead be fixed to not use shallow clones). Sorry for
the inconvenience!
(base) SriGanesh:~ ganeshbalaji$ brew doctor
Please note that these warnings are just used to help the Homebrew maintainers
with debugging if you file an issue. If everything you use Homebrew for is
working fine: please don't worry or file an issue; just ignore this. Thanks!

Warning: "config" scripts exist outside your system or Homebrew directories.
`./configure` scripts often look for *-config scripts to determine if
software packages are installed, and which additional flags to use when
compiling and linking.

Having additional scripts in your path can confuse software installed via
Homebrew if the config script overrides a system or Homebrew-provided
script of the same name. We found the following "config" scripts:
  /opt/anaconda3/bin/icu-config
  /opt/anaconda3/bin/krb5-config
  /opt/anaconda3/bin/freetype-config
  /opt/anaconda3/bin/xslt-config
  /opt/anaconda3/bin/libpng16-config
  /opt/anaconda3/bin/python3.7-config
  /opt/anaconda3/bin/libpng-config
  /opt/anaconda3/bin/xml2-config
  /opt/anaconda3/bin/python3.7m-config
  /opt/anaconda3/bin/python3-config
  /opt/anaconda3/bin/curl-config
  /opt/anaconda3/bin/ncursesw6-config
  /opt/anaconda3/bin/pcre-config

Warning: Broken symlinks were found. Remove them with `brew cleanup`:
  /usr/local/share/man/man1/brew-cask.1
  /usr/local/share/zsh/site-functions/_brew_cask
(base) SriGanesh:~ ganeshbalaji$ brew cleanup
Pruned 2 symbolic links from /usr/local
(base) SriGanesh:~ ganeshbalaji$ brew update
Error: 
  homebrew-core is a shallow clone.
  homebrew-cask is a shallow clone.
To `brew update`, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
These commands may take a few minutes to run due to the large size of the repositories.
This restriction has been made on GitHub's request because updating shallow
clones is an extremely expensive operation due to the tree layout and traffic of
Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you
automatically to avoid repeatedly performing an expensive unshallow operation in
CI systems (which should instead be fixed to not use shallow clones). Sorry for
the inconvenience!
(base) SriGanesh:~ ganeshbalaji$ rew update-reset
-bash: rew: command not found
(base) SriGanesh:~ ganeshbalaji$ brew update-reset
==> Fetching /usr/local/Homebrew...
remote: Enumerating objects: 288, done.
remote: Counting objects: 100% (288/288), done.
remote: Compressing objects: 100% (32/32), done.
remote: Total 345 (delta 254), reused 284 (delta 253), pack-reused 57
Receiving objects: 100% (345/345), 91.48 KiB | 282.00 KiB/s, done.
Resolving deltas: 100% (260/260), completed with 171 local objects.
From https://github.com/Homebrew/brew
   c538d4d84..d37c8c99f  master     -> origin/master

==> Resetting /usr/local/Homebrew...
Branch 'master' set up to track remote branch 'master' from 'origin'.
Reset branch 'master'

==> Fetching /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask...
remote: Enumerating objects: 102, done.
remote: Counting objects: 100% (102/102), done.
remote: Compressing objects: 100% (44/44), done.
remote: Total 80 (delta 60), reused 56 (delta 36), pack-reused 0
Unpacking objects: 100% (80/80), done.
From https://github.com/Homebrew/homebrew-cask
   0737253c66..edb284d50a  master     -> origin/master

==> Resetting /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask...
Branch 'master' set up to track remote branch 'master' from 'origin'.
Reset branch 'master'
Your branch is up to date with 'origin/master'.

==> Fetching /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core...


remote: Enumerating objects: 363484, done.
remote: Counting objects: 100% (363484/363484), done.
remote: Compressing objects: 100% (97778/97778), done.
remote: Total 359177 (delta 269809), reused 350490 (delta 261345), pack-reused 0
Receiving objects: 100% (359177/359177), 140.15 MiB | 9.29 MiB/s, done.
Resolving deltas: 100% (269809/269809), completed with 4277 local objects.



From https://github.com/Homebrew/homebrew-core
   5279195ccd..d60cc16bba  master     -> origin/master

==> Resetting /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core...
Branch 'master' set up to track remote branch 'master' from 'origin'.
Reset branch 'master'
Your branch is up to date with 'origin/master'.

(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ brew update
Error: 
  homebrew-core is a shallow clone.
  homebrew-cask is a shallow clone.
To `brew update`, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
These commands may take a few minutes to run due to the large size of the repositories.
This restriction has been made on GitHub's request because updating shallow
clones is an extremely expensive operation due to the tree layout and traffic of
Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you
automatically to avoid repeatedly performing an expensive unshallow operation in
CI systems (which should instead be fixed to not use shallow clones). Sorry for
the inconvenience!
(base) SriGanesh:~ ganeshbalaji$ git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow




remote: Enumerating objects: 537715, done.
remote: Counting objects: 100% (537675/537675), done.
remote: Compressing objects: 100% (193494/193494), done.
remote: Total 529075 (delta 338364), reused 523440 (delta 332733), pack-reused 0
Receiving objects: 100% (529075/529075), 200.72 MiB | 6.31 MiB/s, done.
Resolving deltas: 100% (338364/338364), completed with 3963 local objects.
From https://github.com/Homebrew/homebrew-core
   d60cc16bba..9c323340d4  master     -> origin/master
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ 
(base) SriGanesh:~ ganeshbalaji$ git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
remote: Enumerating objects: 167126, done.
remote: Counting objects: 100% (154844/154844), done.
remote: Compressing objects: 100% (44106/44106), done.
remote: Total 145346 (delta 109294), reused 137081 (delta 101086), pack-reused 0
Receiving objects: 100% (145346/145346), 70.15 MiB | 8.40 MiB/s, done.
Resolving deltas: 100% (109294/109294), completed with 5396 local objects.
(base) SriGanesh:~ ganeshbalaji$ brew update
Updated 1 tap (homebrew/core).
==> Updated Formulae
vulkan-headers
(base) SriGanesh:~ ganeshbalaji$ brew install jenkins-lts
==> Downloading https://homebrew.bintray.com/bottles/openjdk%4011-11.0.9.big_sur.bottle.tar.gz
==> Downloading from https://d29vzk4ow07wi7.cloudfront.net/610ed0bd964812cdce0f6e1a4b8c06fd867861c72
######################################################################## 100.0%
==> Downloading http://mirrors.jenkins.io/war-stable/2.263.3/jenkins.war
==> Downloading from http://ftp-chi.osuosl.org/pub/jenkins/war-stable/2.263.3/jenkins.war
######################################################################## 100.0%
==> Installing dependencies for jenkins-lts: openjdk@11
==> Installing jenkins-lts dependency: openjdk@11
==> Pouring openjdk@11-11.0.9.big_sur.bottle.tar.gz
==> Caveats
For the system Java wrappers to find this JDK, symlink it with
  sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

openjdk@11 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have openjdk@11 first in your PATH, run:
  echo 'export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> /Users/ganeshbalaji/.bash_profile

For compilers to find openjdk@11 you may need to set:
  export CPPFLAGS="-I/usr/local/opt/openjdk@11/include"

==> Summary
🍺  /usr/local/Cellar/openjdk@11/11.0.9: 653 files, 297.2MB
==> Installing jenkins-lts
==> /usr/local/opt/openjdk@11/bin/jar xvf jenkins.war
==> Caveats
Note: When using launchctl the port will be 8080.

To have launchd start jenkins-lts now and restart at login:
  brew services start jenkins-lts
Or, if you don't want/need a background service you can just run:
  jenkins-lts
==> Summary
🍺  /usr/local/Cellar/jenkins-lts/2.263.3: 7 files, 67.2MB, built in 13 seconds
==> Caveats
==> openjdk@11
For the system Java wrappers to find this JDK, symlink it with
  sudo ln -sfn /usr/local/opt/openjdk@11/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-11.jdk

openjdk@11 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have openjdk@11 first in your PATH, run:
  echo 'export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> /Users/ganeshbalaji/.bash_profile

For compilers to find openjdk@11 you may need to set:
  export CPPFLAGS="-I/usr/local/opt/openjdk@11/include"

==> jenkins-lts
Note: When using launchctl the port will be 8080.

To have launchd start jenkins-lts now and restart at login:
  brew services start jenkins-lts
Or, if you don't want/need a background service you can just run:
  jenkins-lts
(base) SriGanesh:~ ganeshbalaji$ export PATH="/usr/local/opt/openjdk@11/bin:$PATH"' >> /Users/ganeshbalaji/.bash_profile
> 
> 
(base) SriGanesh:~ ganeshbalaji$ export PATH="/usr/local/opt/openjdk@11/bin:$PATH" >> /Users/ganeshbalaji/.bash_profile
(base) SriGanesh:~ ganeshbalaji$ brew services start jenkins-lts
(base) SriGanesh:~ ganeshbalaji$ jenkins-lts
Running from: /usr/local/Cellar/jenkins-lts/2.263.3/libexec/jenkins.war
webroot: $user.home/.jenkins
2021-02-02 15:24:11.910+0000 [id=1]	INFO	org.eclipse.jetty.util.log.Log#initialized: Logging initialized @1138ms to org.eclipse.jetty.util.log.JavaUtilLog
2021-02-02 15:24:12.042+0000 [id=1]	INFO	winstone.Logger#logInternal: Beginning extraction from war file
2021-02-02 15:24:13.965+0000 [id=1]	WARNING	o.e.j.s.handler.ContextHandler#setContextPath: Empty contextPath
2021-02-02 15:24:14.067+0000 [id=1]	INFO	org.eclipse.jetty.server.Server#doStart: jetty-9.4.33.v20201020; built: 2020-10-20T23:39:24.803Z; git: 1be68755656cef678b79a2ef1c2ebbca99e25420; jvm 11.0.9+11
2021-02-02 15:24:14.591+0000 [id=1]	INFO	o.e.j.w.StandardDescriptorProcessor#visitServlet: NO JSP Support for /, did not find org.eclipse.jetty.jsp.JettyJspServlet
2021-02-02 15:24:14.665+0000 [id=1]	INFO	o.e.j.s.s.DefaultSessionIdManager#doStart: DefaultSessionIdManager workerName=node0
2021-02-02 15:24:14.665+0000 [id=1]	INFO	o.e.j.s.s.DefaultSessionIdManager#doStart: No SessionScavenger set, using defaults
2021-02-02 15:24:14.667+0000 [id=1]	INFO	o.e.j.server.session.HouseKeeper#startScavenging: node0 Scavenging every 660000ms
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by com.thoughtworks.xstream.core.util.Fields (file:/Users/ganeshbalaji/.jenkins/war/WEB-INF/lib/xstream-1.4.7-jenkins-1.jar) to field java.util.TreeMap.comparator
WARNING: Please consider reporting this to the maintainers of com.thoughtworks.xstream.core.util.Fields
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
2021-02-02 15:24:15.350+0000 [id=1]	INFO	hudson.WebAppMain#contextInitialized: Jenkins home directory: /Users/ganeshbalaji/.jenkins found at: $user.home/.jenkins
2021-02-02 20:54:18.017 java[5730:65962] CoreText note: Client requested name ".SFNS-Regular", it will get Times-Roman rather than the intended font. All system UI font access should be through proper APIs such as CTFontCreateUIFontForLanguage() or +[NSFont systemFontOfSize:].
2021-02-02 20:54:18.018 java[5730:65962] CoreText note: Set a breakpoint on CTFontLogSystemFontNameRequest to debug.
2021-02-02 20:54:18.025 java[5730:65962] CoreText note: Client requested name ".SFNS-Bold", it will get Times-Roman rather than the intended font. All system UI font access should be through proper APIs such as CTFontCreateUIFontForLanguage() or +[NSFont systemFontOfSize:].
2021-02-02 20:54:18.145 java[5730:65962] CoreText note: Client requested name ".SFNS-Regular", it will get Times-Roman rather than the intended font. All system UI font access should be through proper APIs such as CTFontCreateUIFontForLanguage() or +[NSFont systemFontOfSize:].
2021-02-02 20:54:18.146 java[5730:65962] CoreText note: Client requested name ".SFNS-Bold", it will get Times-Roman rather than the intended font. All system UI font access should be through proper APIs such as CTFontCreateUIFontForLanguage() or +[NSFont systemFontOfSize:].
2021-02-02 15:24:18.298+0000 [id=1]	INFO	o.e.j.s.handler.ContextHandler#doStart: Started w.@61d34b4{Jenkins v2.263.3,/,file:///Users/ganeshbalaji/.jenkins/war/,AVAILABLE}{/Users/ganeshbalaji/.jenkins/war}
2021-02-02 15:24:18.402+0000 [id=1]	INFO	o.e.j.server.AbstractConnector#doStart: Started ServerConnector@1cbf6e72{HTTP/1.1, (http/1.1)}{0.0.0.0:8080}
2021-02-02 15:24:18.402+0000 [id=1]	INFO	org.eclipse.jetty.server.Server#doStart: Started @7634ms
2021-02-02 15:24:18.403+0000 [id=25]	INFO	winstone.Logger#logInternal: Winstone Servlet Engine running: controlPort=disabled
2021-02-02 15:24:19.247+0000 [id=32]	INFO	jenkins.InitReactorRunner$1#onAttained: Started initialization
2021-02-02 15:24:19.289+0000 [id=30]	INFO	jenkins.InitReactorRunner$1#onAttained: Listed all plugins
2021-02-02 15:24:21.443+0000 [id=34]	INFO	jenkins.InitReactorRunner$1#onAttained: Prepared all plugins
2021-02-02 15:24:21.452+0000 [id=33]	INFO	jenkins.InitReactorRunner$1#onAttained: Started all plugins
2021-02-02 15:24:21.464+0000 [id=33]	INFO	jenkins.InitReactorRunner$1#onAttained: Augmented all extensions
2021-02-02 15:24:23.073+0000 [id=32]	INFO	jenkins.InitReactorRunner$1#onAttained: System config loaded
2021-02-02 15:24:23.074+0000 [id=35]	INFO	jenkins.InitReactorRunner$1#onAttained: System config adapted
2021-02-02 15:24:23.074+0000 [id=35]	INFO	jenkins.InitReactorRunner$1#onAttained: Loaded all jobs
2021-02-02 15:24:23.076+0000 [id=33]	INFO	jenkins.InitReactorRunner$1#onAttained: Configuration for all jobs updated
2021-02-02 15:24:23.108+0000 [id=50]	INFO	hudson.model.AsyncPeriodicWork#lambda$doRun$0: Started Download metadata
2021-02-02 15:24:23.139+0000 [id=50]	INFO	hudson.util.Retrier#start: Attempt #1 to do the action check updates server
2021-02-02 15:24:24.394+0000 [id=36]	INFO	o.s.c.s.AbstractApplicationContext#prepareRefresh: Refreshing org.springframework.web.context.support.StaticWebApplicationContext@658c8cb0: display name [Root WebApplicationContext]; startup date [Tue Feb 02 20:54:24 IST 2021]; root of context hierarchy
2021-02-02 15:24:24.394+0000 [id=36]	INFO	o.s.c.s.AbstractApplicationContext#obtainFreshBeanFactory: Bean factory for application context [org.springframework.web.context.support.StaticWebApplicationContext@658c8cb0]: org.springframework.beans.factory.support.DefaultListableBeanFactory@4f8abf78
2021-02-02 15:24:24.412+0000 [id=36]	INFO	o.s.b.f.s.DefaultListableBeanFactory#preInstantiateSingletons: Pre-instantiating singletons in org.springframework.beans.factory.support.DefaultListableBeanFactory@4f8abf78: defining beans [authenticationManager]; root of factory hierarchy
2021-02-02 15:24:24.667+0000 [id=36]	INFO	o.s.c.s.AbstractApplicationContext#prepareRefresh: Refreshing org.springframework.web.context.support.StaticWebApplicationContext@78376191: display name [Root WebApplicationContext]; startup date [Tue Feb 02 20:54:24 IST 2021]; root of context hierarchy
2021-02-02 15:24:24.667+0000 [id=36]	INFO	o.s.c.s.AbstractApplicationContext#obtainFreshBeanFactory: Bean factory for application context [org.springframework.web.context.support.StaticWebApplicationContext@78376191]: org.springframework.beans.factory.support.DefaultListableBeanFactory@2d71705d
2021-02-02 15:24:24.669+0000 [id=36]	INFO	o.s.b.f.s.DefaultListableBeanFactory#preInstantiateSingletons: Pre-instantiating singletons in org.springframework.beans.factory.support.DefaultListableBeanFactory@2d71705d: defining beans [filter,legacy]; root of factory hierarchy
2021-02-02 15:24:24.912+0000 [id=36]	INFO	jenkins.install.SetupWizard#init: 

*************************************************************
*************************************************************
*************************************************************

Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

5dd11d52e5f74758b7f89dc9b1a6d31a

This may also be found at: /Users/ganeshbalaji/.jenkins/secrets/initialAdminPassword

*************************************************************
*************************************************************
*************************************************************

2021-02-02 15:24:37.903+0000 [id=50]	INFO	h.m.DownloadService$Downloadable#load: Obtained the updated data file for hudson.tasks.Maven.MavenInstaller
2021-02-02 15:24:37.906+0000 [id=50]	INFO	hudson.util.Retrier#start: Performed the action check updates server successfully at the attempt #1
2021-02-02 15:24:37.914+0000 [id=50]	INFO	hudson.model.AsyncPeriodicWork#lambda$doRun$0: Finished Download metadata. 14,796 ms
2021-02-02 15:24:56.615+0000 [id=36]	INFO	jenkins.InitReactorRunner$1#onAttained: Completed initialization
2021-02-02 15:24:56.648+0000 [id=24]	INFO	hudson.WebAppMain$3#run: Jenkins is fully up and running
2021-02-02 15:25:28.697+0000 [id=15]	INFO	hudson.PluginManager#install: Starting installation of a batch of 19 plugins plus their dependencies
2021-02-02 15:25:28.700+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of cloudbees-folder on behalf of admin
2021-02-02 15:25:28.700+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of trilead-api for plugin antisamy-markup-formatter
2021-02-02 15:25:28.702+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of token-macro for plugin build-timeout
2021-02-02 15:25:28.703+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of structs for plugin token-macro
2021-02-02 15:25:28.703+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jaxb for plugin structs
2021-02-02 15:25:28.704+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jdk-tool for plugin structs
2021-02-02 15:25:28.705+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-step-api for plugin token-macro
2021-02-02 15:25:28.706+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of plain-credentials for plugin credentials-binding
2021-02-02 15:25:28.708+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of credentials for plugin plain-credentials
2021-02-02 15:25:28.711+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of ssh-credentials for plugin credentials-binding
2021-02-02 15:25:28.714+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-api for plugin timestamper
2021-02-02 15:25:28.719+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of scm-api for plugin workflow-api
2021-02-02 15:25:28.721+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-durable-task-step for plugin ws-cleanup
2021-02-02 15:25:28.721+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of script-security for plugin workflow-durable-task-step
2021-02-02 15:25:28.722+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-support for plugin workflow-durable-task-step
2021-02-02 15:25:28.723+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of durable-task for plugin workflow-durable-task-step
2021-02-02 15:25:28.729+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of matrix-project for plugin ws-cleanup
2021-02-02 15:25:28.730+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of junit for plugin matrix-project
2021-02-02 15:25:28.744+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of bootstrap4-api for plugin junit
2021-02-02 15:25:28.745+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of font-awesome-api for plugin bootstrap4-api
2021-02-02 15:25:28.746+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of plugin-util-api for plugin font-awesome-api
2021-02-02 15:25:28.751+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of popper-api for plugin bootstrap4-api
2021-02-02 15:25:28.751+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jquery3-api for plugin bootstrap4-api
2021-02-02 15:25:28.752+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jackson2-api for plugin junit
2021-02-02 15:25:28.759+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of snakeyaml-api for plugin jackson2-api
2021-02-02 15:25:28.759+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of echarts-api for plugin junit
2021-02-02 15:25:28.761+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of display-url-api for plugin junit
2021-02-02 15:25:28.762+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of checks-api for plugin junit
2021-02-02 15:25:28.764+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of resource-disposer for plugin ws-cleanup
2021-02-02 15:25:28.765+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of command-launcher for plugin resource-disposer
2021-02-02 15:25:28.773+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-cps for plugin gradle
2021-02-02 15:25:28.774+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of ace-editor for plugin workflow-cps
2021-02-02 15:25:28.777+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of bouncycastle-api for plugin ace-editor
2021-02-02 15:25:28.779+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-scm-step for plugin workflow-cps
2021-02-02 15:25:28.780+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-job for plugin gradle
2021-02-02 15:25:28.785+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-basic-steps for plugin gradle
2021-02-02 15:25:28.788+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of mailer for plugin workflow-basic-steps
2021-02-02 15:25:28.789+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of apache-httpcomponents-client-4-api for plugin workflow-basic-steps
2021-02-02 15:25:28.792+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-milestone-step for plugin workflow-aggregator
2021-02-02 15:25:28.793+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-stage-view for plugin workflow-aggregator
2021-02-02 15:25:28.794+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-rest-api for plugin pipeline-stage-view
2021-02-02 15:25:28.795+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-graph-analysis for plugin pipeline-rest-api
2021-02-02 15:25:28.795+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-input-step for plugin pipeline-graph-analysis
2021-02-02 15:25:28.796+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-stage-step for plugin pipeline-graph-analysis
2021-02-02 15:25:28.804+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of handlebars for plugin pipeline-stage-view
2021-02-02 15:25:28.811+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of momentjs for plugin pipeline-stage-view
2021-02-02 15:25:28.813+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-build-step for plugin workflow-aggregator
2021-02-02 15:25:28.815+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-model-definition for plugin workflow-aggregator
2021-02-02 15:25:28.816+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-model-extensions for plugin pipeline-model-definition
2021-02-02 15:25:28.817+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-model-api for plugin pipeline-model-extensions
2021-02-02 15:25:28.818+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-cps-global-lib for plugin pipeline-model-definition
2021-02-02 15:25:28.818+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of git-server for plugin workflow-cps-global-lib
2021-02-02 15:25:28.820+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of git-client for plugin git-server
2021-02-02 15:25:28.821+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jsch for plugin git-client
2021-02-02 15:25:28.821+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of workflow-multibranch for plugin pipeline-model-definition
2021-02-02 15:25:28.822+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of branch-api for plugin workflow-multibranch
2021-02-02 15:25:28.822+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of pipeline-stage-tags-metadata for plugin pipeline-model-definition
2021-02-02 15:25:28.823+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of lockable-resources for plugin workflow-aggregator
2021-02-02 15:25:28.829+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of jjwt-api for plugin github-branch-source
2021-02-02 15:25:28.830+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of github-api for plugin github-branch-source
2021-02-02 15:25:28.832+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of okhttp-api for plugin github-api
2021-02-02 15:25:28.835+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of github for plugin github-branch-source
2021-02-02 15:25:28.837+0000 [id=15]	INFO	hudson.model.UpdateSite$Plugin#deploy: Adding dependent install of git for plugin github
2021-02-02 15:25:33.986+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading cloudbees-folder
2021-02-02 15:25:36.179+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: cloudbees-folder
2021-02-02 15:25:36.180+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of trilead-api on behalf of admin
2021-02-02 15:25:38.486+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading trilead-api
2021-02-02 15:25:42.675+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: trilead-api
2021-02-02 15:25:42.675+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of antisamy-markup-formatter on behalf of admin
2021-02-02 15:25:45.456+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading antisamy-markup-formatter
2021-02-02 15:25:46.845+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: antisamy-markup-formatter
2021-02-02 15:25:46.845+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of jaxb on behalf of admin
2021-02-02 15:25:49.698+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading jaxb
2021-02-02 15:25:51.929+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: jaxb
2021-02-02 15:25:51.929+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of jdk-tool on behalf of admin
2021-02-02 15:25:55.322+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading jdk-tool
2021-02-02 15:25:59.766+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: jdk-tool
2021-02-02 15:25:59.767+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of structs on behalf of admin
2021-02-02 15:26:02.402+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading structs
2021-02-02 15:26:02.489+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: structs
2021-02-02 15:26:02.489+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of workflow-step-api on behalf of admin
2021-02-02 15:26:04.825+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading workflow-step-api
2021-02-02 15:26:05.137+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: workflow-step-api
2021-02-02 15:26:05.137+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of token-macro on behalf of admin
2021-02-02 15:26:07.608+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading token-macro
2021-02-02 15:26:09.690+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: token-macro
2021-02-02 15:26:09.690+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of build-timeout on behalf of admin
2021-02-02 15:26:11.960+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading build-timeout
2021-02-02 15:26:12.006+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Installation successful: build-timeout
2021-02-02 15:26:12.006+0000 [id=83]	INFO	h.model.UpdateCenter$DownloadJob#run: Starting the installation of credentials on behalf of admin
2021-02-02 15:26:14.059+0000 [id=83]	INFO	h.m.UpdateCenter$UpdateCenterConfiguration#download: Downloading credentials
2








