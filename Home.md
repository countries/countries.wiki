### Get all countries names and continents:

In lib/countries/data/countries:

```ruby
require 'yaml'; Dir['*'].map { |f| y = YAML.load(File.read(f)); data = y.to_a.last.last; [data["continent"], data["name"]] }
```