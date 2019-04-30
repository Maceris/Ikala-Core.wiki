**Please note this is a work in progress**

Okay so the system is cool, but how do you actually use it?

# Setting up a plugin
A plugin will need the Ikala-Core library to compile.

# Important files

# Setting up the build process

## Using Ant

Here is an example `build.xml` for building plugin jars.

```
<?xml version="1.0" encoding="UTF-8"?>
<project name="Ikala-Example" default="compileTest" basedir=".">
	<!-- set global properties for this build -->
	<property name="src" location="src" />
	<property name="test" location="test" />
	<property name="build" location="bin" />
	<property name="dist" location="Jars" />
	<property name="doc" location="javadoc" />
	<property name="lib.dir" location="include" />
	<property name="packages" value="com.example.*" />

	<!-- Set up paths for includes -->
	<path id="classpath.base">
		<pathelement location="${lib.dir}/ICore.jar" />
		<!-- Include libraries here -->
	</path>

	<path id="classpath.test">
		<pathelement location="${test}" />
		<pathelement location="${src}" />
		<path refid="classpath.base" />
	</path>

	<target name="init">
		<!-- Create the time stamp -->
		<tstamp />
		<!-- Create the build directory structure used by compile -->
		<mkdir dir="${build}" />
	</target>

	<target name="compile" depends="init" description="Compile the source">
		<!-- Compile the java code from ${src} into ${build} -->
		<javac srcdir="${src}" destdir="${build}" includeAntRuntime="false">
			<classpath refid="classpath.base" />
		</javac>
		<!-- Copy over property files for localization -->
		<copy verbose="${verbose}" todir="${build}" preservelastmodified="false">
			<fileset dir="${src}">
				<include name="**/*.properties" />
			</fileset>
		</copy>
	</target>

	<target name="compileTest" depends="compile" description="Compile the JUnit tests">
		<javac srcdir="${test}" destdir="${build}" includeAntRuntime="false">
			<classpath refid="classpath.test" />
		</javac>
	</target>

	<target name="test" depends="compileTest"  description="Run all JUnit tests">
		<junit>
			<classpath>
				<pathelement location="${build}" />
				<path refid="classpath.test" />
			</classpath>
			<formatter type="brief" usefile="false" />
			<batchtest>
				<fileset dir="${test}" includes="**/Test*" />
			</batchtest>
		</junit>
	</target>

	<target name="javadoc" description="Generate javadoc">
		<javadoc access="package" author="true" destdir="${doc}" nodeprecated="false" nodeprecatedlist="false" noindex="false" nonavbar="false" notree="false" packagenames="${packages}" source="1.8" sourcepath="${src}" splitindex="true" use="true" version="true">
			<classpath refid="classpath.base" />
		</javadoc>
	</target>

	<target name="dist" depends="compile,javadoc" description="Generate jars for distribution">
		<!-- Create the distribution directory -->
		<mkdir dir="${dist}" />
	
		<!-- Creates the build, source, and javadoc jars -->
		<jar jarfile="${dist}/ikala-example.jar" basedir="${build}">
			<!-- Include all the library jars except javadoc, source, and Ikala-Core jars -->
			<zipgroupfileset dir="${lib.dir}" includes="**/*.jar" excludes="**/*-javadoc.jar, **/*-sources.jar, **/ICore*.jar"/>
		</jar>
		<jar jarfile="${dist}/ikala-example-sources.jar" basedir="${src}" />
		<jar jarfile="${dist}/ikala-example-javadoc.jar" basedir="${doc}" />
	</target>

	<target name="clean" description="Clean up">
		<!-- Delete the build and dist directory trees -->
		<delete dir="${build}" />
		<delete dir="${dist}" />
	</target>
</project>
```
