# C++ features

## C++23 features

### C++23 core language features

|  Feature  |  Paper(s)  | 対応方針 | 対応状況 |
| ---- | ---- | --- | --- |
|  Literal suffix for (signed) `size_t`  |  P0330R8  | |
|  Make () more optional for lambdas  |  P1102R2  | |
| `if consteval` |  P1938R3 | |
| Removing Garbage Collection Support |  P2186R2 | |
| DR: C++ Identifier Syntax using Unicode Standard Annex 31 | P1949R7 | |
| DR: Allow duplicate attributes | P2156R1 | |
| Narrowing contextual conversions in `static_assert` and `constexpr` if |P1401R5 | |
| Trimming whitespaces before line splicing | P2223R2 | |
| Make declaration order layout mandated | P1847R4 | |
| Removing mixed wide string literal concatenation | P2201R1 | |
| Explicit object parameter (deducing this) | P0847R7 | |
| `auto(x)` and `auto{x}` | P0849R8 | |
| Change scope of lambda trailing-return-type | P2036R3 | |
| `#elifdef` and `#elifndef` | P2334R1 | |
| Non-literal variables (and labels and gotos) in `constexpr` functions | P2242R3 | |
| Consistent character literal encoding | P2316R2 | |
| Character sets and encodings | P2314R4 | |
| Extend init-statement (of for loop) to allow alias-declaration | P2360R0 | |
| Multidimensional subscript operator | P2128R6 | |
| Attributes on lambdas | P2173R1 | |
| DR: Adjusting the value of feature-test macro `__cpp_concepts` | P2493R0 | |
| `#warning` | P2437R1 | |
| Remove non-encodable wide character literals and multicharacter wide character literals | P2362R3 | |
| Labels at the end of compound statements | P2324R2 | |
| Delimited escape sequences | P2290R3 | |
| Named universal character escapes | P2071R2 | |
| Relaxing some constexpr restrictions | P2448R2 | |
| Simpler implicit move | P2266R3 | |
| static operator() | P1169R4 | |
| Requirements for optional extended floating-point types | P1467R9 | |
| Class template argument deduction from inherited constructors | P2582R1 | |
| Attribute `[[assume]]` | P1774R8 | |
| Support for UTF-8 as a portable source file encoding | P2295R6 | |
| DR: De-deprecating `volatile` bitwise compound assignment operations | P2327R1 | |
| DR: Relax requirements on `wchar_t` to match existing practices | P2460R2 | |
| DR: Using unknown pointers and references in constant expressions | P2280R4 | |
| DR: The Equality Operator You Are Looking For | P2468R2 | |
| DR: `char8_t` Compatibility and Portability Fix | P2513R4 | |
| static operator[] | P2589R0 | |
| Permitting static constexpr variables in constexpr functions | P2647R1 | |
| Extending the lifetime of temporaries in range-based for loop initializer | P2718R0
| DR: Meaningful exports | P2615R0 | |
| DR: `consteval` needs to propagate up | P2564R0 | |

### C++23 library features

|  Feature  |  Paper(s)  | 対応方針 | 対応状況 |
| ---- | ---- | --- | --- |
| Stacktrace library | P0881R7 P2301R1 | |
| `<stdatomic.h>` | P0943R6 | |
| `std::is_scoped_enum` | P1048R1 | |
| `std::basic_string::contains()`, `std::basic_string_view::contains()` | P1679R3 | |
| `std::to_underlying` | P1682R3 | |
| Relaxing requirements for `time_point<>::clock` | P2212R2 | |
| DR: `std::visit()` for classes derived from `std::variant` | P2162R2 | |
| DR: Conditionally borrowed ranges | P2017R1 | |
| DR: Repairing input range adaptors and `std::counted_iterator` | P2259R1 | |
| Providing size feedback in the Allocator interface | P0401R6 | |
| `<spanstream>`: string-stream with `std::span`-based buffer | P0448R4 | |
| `std::out_ptr()`, `std::inout_ptr()` | P1132R8 | |
| `constexpr type_info::operator==()` | P1328R1 | |
| Iterator pair constructors for `std::stack` and `std::queue` | P1425R4 | |
| Non-deduction context for allocators in container deduction guides | P1518R2 | |
| `ranges::starts_with()` and `ranges::ends_with()` | P1659R3 | |
| Prohibiting `std::basic_string` and `std::basic_string_view` construction from `nullptr` | P2166R1 | |
| `std::invoke_r()` | P2136R3 | |
| Range constructor for `std::basic_string_view` | P1989R2 | |
| Default template arguments for `std::pair`'s forwarding constructor | P1951R1 ||
| Remove Garbage Collection and Reachability-Based Leak Detection (library support)| P2186R2 ||
| DR: `views::join` should join all views of ranges | P2328R1 ||
| DR: view does not require `default_initializable` | P2325R3 ||
| DR: Range adaptor objects bind arguments by value | P2281R1 ||
| DR: `constexpr` for `std::optional` and `std::variant` | P2231R1 ||
| DR: `std::format()` improvements | P2216R3 ||
| DR: `views::lazy_split` and redesigned `views::split` | P2210R2 ||
| zip: `views::zip`, `views::zip_transform`, `views::adjacent`, and `views::adjacent_transform` | P2321R2 ||
| Heterogeneous erasure overloads for associative containers | P2077R3 ||
| `std::byteswap()` | P1272R4 ||
| Printing volatile T* | P1147R1 ||
| `basic_string::resize_and_overwrite()` | P1072R10 ||
| Monadic operations for `std::optional` | P0798R8 ||
| `std::move_only_function` | P0288R9 ||
| Add a conditional noexcept specification to `std::exchange` | P2401R0 ||
| Require `std::span` & `std::basic_string_view` to be TriviallyCopyable | P2251R1 ||
| Clarifying the status of the “C headers” | P2340R1 ||
| DR: Fix `ranges::istream_view` | P2432R1 ||
| DR: Add support for non-const-formattable types to `std::format` | P2418R2 ||
| DR: view with ownership | P2415R2 ||
| DR: Fixing locale handling in chrono formatters | P2372R3 ||
| DR: Cleaning up integer-class types | P2393R1 ||
| `<expected>` | P0323R12 P2549R1 ||
| constexpr for `<cmath>` and `<cstdlib>` | P0533R9 ||
| `std::unreachable()` | P0627R6 ||
| Deprecating `std::aligned_storage` and `std::aligned_union` | P1413R3 ||
| `std::reference_constructs_from_temporary` & `std::reference_converts_from_temporary` | P2255R2 ||
| constexpr `std::unique_ptr` | P2273R3 ||
| `ranges::to()` | P1206R7 ||
| Pipe support for user-defined range adaptors | P2387R3 ||
| `ranges::iota()`, `ranges::shift_left()`, and `ranges::shift_right()` | P2440R1 ||
| `views::join_with` | P2441R2 ||
| `views::chunk` and `views::slide` | P2442R1 ||
| `views::chunk_by` | P2443R1 ||
| `std::mdspan`: a non-owning multidimensional array reference | P0009R18 P2599R2 P2604R0 P2613R1 P2763R1 ||
| `<flat_map>` | P0429R9 ||
| `<flat_set>` | P1222R4 ||
| `ranges::find_last()`, `ranges::find_last_if()`, and `ranges::find_last_if_not()` | P1223R5 ||
| Freestanding Library: Easy `<utility>`, `<ranges>`, and `<iterator>` | P1642R11 ||
| `views::stride` | P1899R3 ||
| Formatted output library `<print>` | P2093R14 P2539R3 ||
| Compatibility between `std::tuple` and tuple-like objects | P2165R4 ||
| Rectifying constant iterators, sentinels, and ranges | P2278R4 ||
| Formatting Ranges | P2286R8 ||
| constexpr for integral overloads of `std::to_chars()` and `std::from_chars()`. | P2291R3 ||
| `ranges::contains()` and `ranges::contains_subrange()` | P2302R4 ||
| Ranges fold algorithms | P2322R6 ||
| `views::cartesian_product` | P2374R4 P2540R1 ||
| Adding move-only types support for comparison concepts | P2404R3 ||
| Ranges iterators as inputs to non-ranges algorithms | P2408R5 ||
| constexpr `std::bitset` | P2417R2 ||
| `basic_string::substr() &&` | P2438R2 ||
| `views::as_rvalue` | P2446R2 ||
| Standard Library Modules | P2465R3 ||
| `std::forward_like()` | P2445R1 ||
| Support exclusive mode for `std::fstream` | P2467R1 ||
| `views::repeat` | P2474R2 ||
| Relaxing range adaptors to allow for move-only types | P2494R2 ||
| `std::basic_string_view` range constructor should be explicit | P2499R0 ||
| `std::generator`: synchronous coroutine generator for ranges | P2502R2 P2787R0 ||
| Add a conditional noexcept specification to `std::apply` | P2517R1 ||
| Improve default container formatting | P2585R1 ||
| Explicit lifetime management (`std::start_lifetime_as`) | P2590R2 P2679R2 ||
| Clarify handling of encodings in localized formatting of chrono types | P2419R2 ||
| `std::move_iterator` should not always be input_iterator | P2520R0 ||
| Deduction guides update for explicit object parameter call operators | LWG3617 ||
| Deduction guides update for static operator() | P1169R4 ||
| Standard names and library support for extended floating-point types | P1467R9 ||
| DR: `std::basic_format_string` | P2508R1 ||
| Monadic operations for `std::expected` | P2505R5 ||
| DR: Poison Pills are Too Toxic | P2602R2 ||
| `views::enumerate` | P2164R9 ||
| Formatting `std::thread::id` and `std::stacktrace` | P2693R1 ||
| `std::is_implicit_lifetime` | P2674R1 ||
| `std::common_reference_t` of `std::reference_wrapper` should be a reference type | P2655R3 ||
| Disallowing user specialization of `std::allocator_traits` | P2652R0 ||
| Deprecating `std::numeric_limits::has_denorm` | P2614R2 ||
| `std::barrier`'s phase completion guarantees | P2588R3 ||
| Making Multi-Param Constructors Of views explicit | P2711R1 ||
| Relaxing Ranges Just A Smidge | P2609R3 ||

