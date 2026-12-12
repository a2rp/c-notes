# 080 - Practice Modeling a Structure

**Course section:** C structures and related types

**Prerequisites:** Chapter 079 - Model Related Data with a Structure, Chapter 066 - Pass Information to a Function

**Core idea:** A good structure groups fields that describe one thing, while functions use that record to perform focused operations.

| [Previous: Model Related Data with a Structure](079-model-related-data-with-a-structure.md) | [All chapters](../README.md) | [Next: Nest Structures to Describe Related Details](081-nest-structures-to-describe-related-details.md) |
| --- | :---: | --- |

## Choose fields that belong to one record

Suppose a weather station records a location and one measured reading. These values describe one observation:

```c
struct WeatherReading {
    char station[32];
    double temperature_c;
    int humidity_percent;
};
```

The type gives every record the same set of fields. The character array has fixed capacity, so input must fit and end with a null character.

## Initialize and inspect a record

```c
struct WeatherReading morning = {
    .station = "North Garden",
    .temperature_c = 18.5,
    .humidity_percent = 62
};

printf("%s: %.1f C, %d%% humidity\n",
       morning.station,
       morning.temperature_c,
       morning.humidity_percent);
```

The dot operator selects the member. The `%` in the output format is written as `%%` because a literal percent sign is needed.

## Validate record rules in a function

The structure can hold values outside the intended application range. A function can define a validation rule:

```c
int reading_is_valid(const struct WeatherReading *reading)
{
    if (reading == NULL) {
        return 0;
    }
    return reading->temperature_c >= -80.0 &&
           reading->temperature_c <= 80.0 &&
           reading->humidity_percent >= 0 &&
           reading->humidity_percent <= 100;
}
```

For a pointer to a structure, use `->` to access a member. `reading->temperature_c` is shorthand for `(*reading).temperature_c`.

## Pass a record by value or by pointer

For a small record that a function only reads, passing by value is simple. A pointer avoids copying and is useful for large records. Add `const` when the function should only read through the pointer:

```c
double celsius_to_fahrenheit(const struct WeatherReading *reading)
{
    return reading->temperature_c * 9.0 / 5.0 + 32.0;
}
```

The pointer still must be valid and non-null when dereferenced. A real function that accepts nullable pointers should check them.

## Solved review questions

1. **Why group station, temperature, and humidity?** Together they describe one weather observation.
2. **What does `reading->humidity_percent` mean?** Access the member through the structure pointer, equivalent to `(*reading).humidity_percent`.
3. **Why use `const struct WeatherReading *` for a read-only calculation?** It communicates that the function will not modify the record through this pointer.
4. **Can a structure contain a fixed-size character array?** Yes. The array is part of the record and is copied with the structure.
5. **Why validate `humidity_percent`?** The C type permits many integer values, while the domain rule restricts valid humidity percentages to 0 through 100.

## Solved exercises

1. **Is a reading with temperature 20.0 and humidity 100 valid?** Yes, under the validation rule shown.
2. **Is a reading with humidity 101 valid?** No.
3. **Convert 18.5 Celsius to Fahrenheit using the provided formula.** `65.3` degrees Fahrenheit, approximately.
4. **How do you access `station` through a pointer named `current`?** `current->station`.

## Solved coding challenge

Create a `Package` record and a function that calculates shipping cost as base cost plus a per-kilogram charge. Reject a null record or negative mass with a status result.

This small example assumes its floating-point inputs are finite. A production validator should also reject NaN or infinite values when those can enter the program.

```c
struct Package {
    char tracking_code[24];
    double mass_kg;
};

int calculate_shipping(const struct Package *package,
                       double base_cost, double cost_per_kg,
                       double *total_cost)
{
    if (package == NULL || total_cost == NULL ||
        package->mass_kg < 0.0 || base_cost < 0.0 || cost_per_kg < 0.0) {
        return 0;
    }

    *total_cost = base_cost + package->mass_kg * cost_per_kg;
    return 1;
}
```

For a package weighing `2.5` kg, a base cost of `4.00`, and a rate of `1.20` per kilogram, it writes `7.00` and returns `1`. Invalid input returns `0` without writing a result.

| [Previous: Model Related Data with a Structure](079-model-related-data-with-a-structure.md) | [All chapters](../README.md) | [Next: Nest Structures to Describe Related Details](081-nest-structures-to-describe-related-details.md) |
| --- | :---: | --- |

## References

- [Structures](https://en.cppreference.com/w/c/language/struct)
