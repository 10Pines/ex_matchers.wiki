# Built in matchers

* [Equivalence:](#equivalence) 'eq' matcher
* [Collection membership:](#include) 'include' matcher
* [Collection size:](#size) 'be_empty', 'have_items' matchers
* [Regex:](#match) 'match' matcher
* [Expecting errors:](#error) 'raise_error' matcher
* [Comparisons:](#comparisons) 'be_greater_than', 'be_greater_or_equal_than', 'be_less_than', 'be_less_or_equal_than', 'start_with', 'end_with' matchers

## <a name="equivalence"></a> Equivalence
```elixir
expect a_value, to:     eq(another)
expect a_value, to_not: eq(another)
```
```elixir
expect a_float, to:     eq(another)
                within: delta
expect a_float, to_not: eq(another)
                within: delta
```
## <a name="include"></a> Collection membership
```elixir
expect a_string, to:     include(substring)
expect a_string, to_not: include(substring)
```
```elixir
expect a_list, to:     include(element)
expect a_list, to_not: include(element)
```
```elixir
expect a_map_or_tuple, to:     include(key)
expect a_map_or_tuple, to_not: include(key)
```
```elixir
expect a_map, to:     include(key)
              with:   value
expect a_map, to_not: include(key)
              with:   value
```

## <a name="size"></a> Collection size
```elixir
expect a_collection, to:     be_empty
expect a_collection, to_not: be_empty
```
```elixir
expect a_collection, to:     have_items(number)
expect a_collection, to_not: have_items(number)
```
```elixir
expect a_string, to:     be_empty
expect a_string, to_not: be_empty
```
```elixir
expect a_string, to:     have_items(number)
expect a_string, to_not: have_items(number)
```
## <a name="match"></a> Regex
```elixir
expect a_string, to:     match(regex)
expect a_string, to_not: match(regex)
```
## <a name="error"></a> Expecting errors
```elixir
expect a_function, to:   raise_error(an_error)
expect a_function, to:   raise_error(an_error)
                   with: a_message
```

## <a name="comparisons"></a> Comparisons
```elixir
expect a_number, to:     be_less_than(another)
expect a_number, to_not: be_less_than(another)
```
```elixir
expect a_number, to:     be_less_or_equal_than(another)
expect a_number, to_not: be_less_or_equal_than(another)
```
```elixir
expect a_number, to:     be_greater_than(another)
expect a_number, to_not: be_greater_than(another)
```
```elixir
expect a_number, to:     be_greater_or_equal_than(another)
expect a_number, to_not: be_greater_or_equal_than(another)
```
```elixir
expect a_string, to:     start_with(another)
expect a_string, to_not: start_with(another)
```
```elixir
expect a_string, to:     end_with(another)
expect a_string, to_not: end_with(another)
```