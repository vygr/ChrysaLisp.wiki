## yaml-data
Basic YAML parser yearning to hit 1.2 parity.

#### Goals
1. Deserialize from YAML lists and maps to ChyrsaLisp list and properties data structures
2. Serialize from ChrysaLisp lists and properties to YAML lists and maps
3. Support native type conversions (i.e. string "3" to integer). DateTime will depend on support in ChrysaLisp.
4. Optionally convert YAML map keys and values to ChrysaLisp keywords (e.g. `yaml_key: ":yaml_value"` to `:yaml_key :yaml_value`) 
5. Support Anchors, Aliases and Tags. Not sure about Directives yet
6. Scalability 

### Deserialize
