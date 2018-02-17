[![EditorConfig](http://editorconfig.org/logo.png)][editorconfig]

[EditorConfig][] helps developers define and maintain consistent coding styles between different editors and IDEs. Code Climate EditorConfig plugin will validate your project files with your `.editorconfig` configuration.

**Language / Framework:** Any Language

**Checks:** 5

**Categories:** Style

### Enable the Plugin

To enable EditorConfig analysis, add the following to your `.codeclimate.yml` configuration file:

```yaml
plugins:
  editorconfig:
    enabled: true
```

### Configure the plugin

You can customize the `.editorconfig` configuration file name, under the engine's config in your `.codeclimate.yml`:

```yaml
plugins:
  editorconfig:
    enabled: true
    config:
      editorconfig: .editorconfig
```

You can also further customize the `exclude_paths`, `include_paths` beyond the global scope as well.

### Understand the plugin

For more information about all the checks available and their configuration options, please check out the [plugin documentation](https://github.com/ahmadnassri/codeclimate-editorconfig)

[editorconfig]: http://editorconfig.org/
