Basically a theme is a plugin.

# Create an empty plugin

See [[Create-a-plugin]]

# Provide an extension point for each theme contained in your plugin

```
@Extension
public class MySpecialThemeProvider extends BaseThemeProvider implements ThemeProvider, ThemeProviderHook {
    @Override
    public String getName() {
        return "MySpecial";
    }

    @Override
    public String getCss() {
        return getCssFromInputStream(MySpecialThemeProvider.class.getResourceAsStream(getName() + ".css"));
    }

    @Override
    public IconMode getIconMode() {
        return IconMode.WHITE; // Decide if you need the white or the black icons.
    }
}
```

## Add CSS

For each plugin you must provide a css file in the resources folder in the same namespace as your extension point.

So for `src/main/java/org/correomqtt/plugin/myspecial/MySpecialThemeProvider.java` you must provide `src/main/resources/org/correomqtt/myspecial/MySpecial.css`. 
