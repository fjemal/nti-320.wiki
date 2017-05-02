<!> Building RPMs should NEVER be done with the root user. It should ALWAYS be done with an unprivileged user. 
Building RPMs as root might damage your system. You have been warned.

#Check that you have rpmbuild installed

rpmbuild --showrc
sudo yum install rpm-build
# the package containing /usr/bin/rpmbuild is called rpm-build (that is, with a dash in the package name).
sudo yum install redhat-rpm-config
#Create directories for RPM building under your home
#to avoid possible system libraries and other files damage, you should NEVER build an RPM with the root user
#To build RPMs with an unprivileged user, you must create a directory structure for that purpose, 
#and then create the .rpmmacros file under your home directory overriding the default location of the RPM building tree to the one you created.
mkdir -p ~/rpmbuild/{BUILD,RPMS,SOURCES,SPECS,SRPMS}
echo '%_topdir %(echo $HOME)/rpmbuild' > ~/.rpmmacros
fadliebra2012@rpm-b rpmbuild]$ ls -l -all
total 20
drwxrwxr-x. 8 fadliebra2012 fadliebra2012  4096 May  1 22:09 .
drwx------. 4 fadliebra2012 fadliebra2012  4096 May  2 18:12 ..
drwxrwxr-x. 2 fadliebra2012 fadliebra2012     6 May  1 19:49 BUILD
drwxr-xr-x. 2 fadliebra2012 fadliebra2012     6 May  1 21:31 BUILDROOT
drwxrwxr-x. 2 fadliebra2012 fadliebra2012     6 May  1 19:49 RPMS
drwxrwxr-x. 2 fadliebra2012 fadliebra2012     6 May  1 21:51 SOURCES
drwxrwxr-x. 2 fadliebra2012 fadliebra2012     6 May  1 19:49 SPECS
drwxrwxr-x. 2 fadliebra2012 fadliebra2012     6 May  1 19:49 SRPMS

#you will most probably need to install make to build software (even software that is not written in C or in a compiled language usually uses Makefiles for its install process)


sudo yum install make
BUILD. BUILD is used as scratch space to actually compile the software.
RPMS. RPMS contains the binary RPM that rpmbuild builds.
SOURCES. SOURCES is for source code.
SPECS. SPECS contains your spec file or files—one spec file per RPM you want to build.
SRPMS. SRPMS contains the source RPM built during the process.


Name:           Test
Version:        1.0
Release:        1%{?dist}
Summary:        Test rpm spec file
Group:          nti-320
License:        open
URL:            https://github.com/fjemal/nti-320/wiki/Build-an-RPM-building-server-to-build-things
Source0:
BuildRequires:
Requires:
%description
this simple test of rpm build servse
%prep
%setup -q
%build
%configure
make %{?_smp_mflags}
%install
make install DESTDIR=%{buildroot}
%files
%doc
%changelog

#Anything with % before is a a Macros. Macros can be used to set a variable, and there are a few that are already set. 
#To see these macros look in /usr/lib/rpm/macros or /usr/share/doc/rpm-[version]/macros, where [version] is the version of rpm
#The value of the macro is returned by putting the name of the macro in curly braces: %{ }.
%description : Add a short description of your package.
%prep : Here is where you file will be untared Just use %setup -q here and it will untar it.
%build : This is where you file is build, %_configure will run ./configure in tengine directory and you need to add "make %{?_smp_mflags} " to create a make file.
%install : Where your software is installed with make install
%files : The list of files that will be installed.
#Once you have your spec file is ready run the below command

rpmbuild -ba test.spec
