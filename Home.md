# Built in matchers

* [Equivalence: 'eq' matcher](#equivalence)
* [Comparisons: 'be_greater_than', 'be_greater_or_equal_than', 'be_less_than', 'be_less_or_equal_than' matchers](#comparisons)
* Collection membership: 'include' matcher
* Collection size: 'be_empty', 'have_items' matchers
* Regex: 'match' matcher
* Expecting errors: 'raise_error' matcher

## <a name="equivalence"></a> Equivalence
```elixir
expect a_value, to: eq(another)
expect a_value, to_not: eq(another)
```
```elixir
expect a_float, to:     eq(another)
                within: delta
expect a_value, to_not: eq(another)
                within: delta
```

## <a name="comparisons"></a> Comparisons