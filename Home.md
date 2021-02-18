Welcome to the taskList wiki!
package br.com.itau.gg.utils;

import br.com.itau.gg.adapter.mainframe.ApiConnectorService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import pl.pojo.tester.api.assertion.Method;

import java.io.File;
import java.io.IOException;
import java.lang.reflect.Modifier;
import java.net.URL;
import java.util.*;

import static pl.pojo.tester.api.assertion.Assertions.assertPojoMethodsFor;

public abstract class PojoTest {

    private static final Logger logger = LoggerFactory.getLogger(ApiConnectorService.class);
    static Class[] modelClassesList;

    //TODO Adicionar novo parametro NON_TESTED_CLASSES
    public static void setup(String classPackage) throws IOException, ClassNotFoundException {
        modelClassesList = findAllClassesInPackage(classPackage, false);
    }

    public static void setup(String classPackage, boolean checkSubPackages) throws IOException, ClassNotFoundException {
        modelClassesList = findAllClassesInPackage(classPackage,checkSubPackages);
    }

    protected void shouldBeWellImplementedTest() {
        for(Class c : modelClassesList) {

            final Class<?> testClass = c;
            try {
                if(!Modifier.isAbstract(testClass.getModifiers())){
                    logger.info("Testando: " + c);
                    assertPojoMethodsFor(testClass).testing(Method.EQUALS).areWellImplemented();
                    assertPojoMethodsFor(testClass).testing(Method.HASH_CODE).areWellImplemented();
                    assertPojoMethodsFor(testClass).testing(Method.GETTER).areWellImplemented();
                    assertPojoMethodsFor(testClass).testing(Method.SETTER).areWellImplemented();
                    assertPojoMethodsFor(testClass).testing(Method.TO_STRING).areWellImplemented();
                    assertPojoMethodsFor(testClass).testing(Method.CONSTRUCTOR).areWellImplemented();

                }

            } catch (NumberFormatException e) {
                logger.error("DEU ERRO NA " + c);
                break;
            }
        }
    }

    public static final Class[] findAllClassesInPackage(String packageName, boolean checkSubPackages) throws IOException, ClassNotFoundException {
        return getClasses(packageName, checkSubPackages);
    }

    /**
     * Scans all classes accessible from the context class loader which belong to the given package and depending on
     * checkSubPackages, we check the subpackages as well.
     *
     * @param packageName The base package
     * @param checkSubPackages Condition to check the subpackages as well (recursively)
     * @return The classes
     * @throws ClassNotFoundException
     * @throws IOException
     */
    private static final Class[] getClasses(String packageName, boolean checkSubPackages)
            throws ClassNotFoundException, IOException {
        ClassLoader classLoader = Thread.currentThread().getContextClassLoader();
        assert classLoader != null;
        String path = packageName.replace('.', '/');
        Enumeration<URL> resources = classLoader.getResources(path);
        List<File> dirs = new ArrayList<File>();
        while (resources.hasMoreElements()) {
            URL resource = resources.nextElement();
            dirs.add(new File(resource.getFile()));
        }
        ArrayList<Class> classes = new ArrayList<Class>();
        for (File directory : dirs) {
            if(!isDirectoryForTestClasses(directory)) {
                classes.addAll(findClasses(directory, packageName, checkSubPackages));
            }
        }
        return classes.toArray(new Class[classes.size()]);
    }

    /**
     * Recursive method used to find all classes in a given directory and depending on
     * checkSubPackages, we check the subpackages as well.
     *
     * @param directory   The base directory
     * @param packageName The package name for classes found inside the base directory
     * @param checkSubPackages Condition to check the subpackages as well (recursively)
     * @return The classes
     * @throws ClassNotFoundException
     */
    private static final List<Class> findClasses(File directory, String packageName, boolean checkSubPackages) throws ClassNotFoundException {
        List<Class> classes = new ArrayList<Class>();
        if (!directory.exists()) {
            return classes;
        }
        File[] files = directory.listFiles();
        for (File file : files) {
            if (file.isDirectory() && checkSubPackages) {
                assert !file.getName().contains(".");
                classes.addAll(findClasses(file, packageName + "." + file.getName(), checkSubPackages));
            } else if (file.getName().endsWith(".class") && !isFileHerokuBuilderClass(file)) {
                classes.add(Class.forName(packageName + '.' + file.getName().substring(0, file.getName().length() - 6)));
            }
        }
        return classes;
    }

    private static boolean isFileHerokuBuilderClass(File file){
        String[] fileNameParts = file.getName().split("$");
        for(String strPart : fileNameParts) {
            if(Objects.nonNull(strPart) && strPart.endsWith("Builder.class")){
                return true;
            }
        }
        return false;
    }

    private static boolean isDirectoryForTestClasses(File dir){
        return dir.getPath().contains("test-classes");
    }

}
