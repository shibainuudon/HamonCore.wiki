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

## C++20 features

### C++20 core language features

|  Feature  |  Paper(s)  | 対応方針 | 対応状況 |
| ---- | ---- | --- | --- |
| Allow lambda-capture [=, this] | P0409R2 | |
| \_\_VA_OPT\_\_ | P0306R4 P1042R1 ||
| Designated initializers | P0329R4 ||
| template-parameter-list for generic lambdas | P0428R2 ||
| Default member initializers for bit-fields | P0683R1 ||
| Initializer list constructors in class template argument deduction | P0702R1 ||
| const&-qualified pointers to members | P0704R1 ||
| Concepts | P0734R0 ||
| Lambdas in unevaluated contexts | P0315R4 ||
| Three-way comparison operator | P0515R3 ||
| DR: Simplifying implicit lambda capture | P0588R1 ||
| init-statements for range-based for | P0614R1 ||
| Default constructible and assignable stateless lambdas | P0624R2 ||
| const mismatch with defaulted copy constructor | P0641R2 ||
| Access checking on specializations | P0692R1 ||
| ADL and function templates that are not visible | P0846R0 ||
| DR: Specify when constexpr function definitions are needed for constant evaluation | P0859R0 ||
| Attributes [[likely]] and [[unlikely]] | P0479R5 ||
| Make typename more optional | P0634R3 ||
| Pack expansion in lambda init-capture | P0780R2 ||
| Attribute [[no_unique_address]] | P0840R2 ||
| Conditionally Trivial Special Member Functions | P0848R3 ||
| DR: Relaxing the structured bindings customization point finding rules | P0961R1 ||
| DR: Relaxing the range-for loop customization point finding rules | P0962R1 ||
| DR: Allow structured bindings to accessible members | P0969R0 ||
| Destroying operator delete | P0722R3 ||
| Class types in non-type template parameters | P0732R2 ||
| Deprecate implicit capture of this via [=] | P0806R2 ||
| explicit(bool) | P0892R2 ||
| Integrating feature-test macros | P0941R2 ||
| Prohibit aggregates with user-declared constructors | P1008R1 ||
| constexpr virtual function | P1064R0 ||
| Consistency improvements for comparisons | P1120R0 ||
| char8_t | P0482R6 ||
| std::is_constant_evaluated() | P0595R2 ||
| constexpr try-catch blocks | P1002R1 ||
| Immediate functions (consteval) | P1073R3 ||
| Nested inline namespaces | P1094R2 ||
| Yet another approach for constrained declarations | P1141R2 ||
| Signed integers are two's complement | P1236R1 ||
| dynamic_cast and polymorphic typeid in constant expressions | P1327R1 ||
| Changing the active member of a union inside constexpr | P1330R0 ||
| Coroutines | P0912R5 ||
| Parenthesized initialization of aggregates | P0960R3 ||
| DR: Array size deduction in new-expressions | P1009R2 ||
| Modules | P1103R3 ||
| Stronger Unicode requirements | P1041R4 P1139R2 ||
| <=> != == | P1185R2 ||
| DR: Explicitly defaulted functions with different exception specifications | P1286R2 ||
| Lambda capture and storage class specifiers of structured bindings | P1091R3 P1381R1 ||
| Permit conversions to arrays of unknown bound | P0388R4 ||
| constexpr container operations | P0784R7 ||
| Deprecating some uses of volatile | P1152R4 ||
| constinit | P1143R2 ||
| Deprecate comma operator in subscripts | P1161R3 ||
| [[nodiscard]] with message | P1301R4 ||
| Trivial default initialization in constexpr functions | P1331R2 ||
| Unevaluated asm-declaration in constexpr functions | P1668R1 ||
| using enum | P1099R5 ||
| Synthesizing three-way comparison for specified comparison category | P1186R3 ||
| DR: [[nodiscard]] for constructors | P1771R1 ||
| Class template argument deduction for alias templates | P1814R0 ||
| Class template argument deduction for aggregates | P1816R0 P2082R1 ||
| DR: Implicit move for more local objects and rvalue references | P1825R0 ||
| Allow defaulting comparisons by value | P1946R0 ||
| Remove std::weak_equality and std::strong_equality | P1959R0 ||
| Inconsistencies with non-type template parameters | P1907R1 ||
| DR: Pseudo-destructors end object lifetimes | P0593R6 ||
| DR: Converting from T* to bool should be considered narrowing | P1957R2 ||

### C++20 library features

|  Feature  |  Paper(s)  | 対応方針 | 対応状況 |
| ---- | ---- | --- | --- |
| std::endian | P0463R1 |hamon::endianを定義|済|
| Extending std::make_shared() to support arrays | P0674R1 ||
| Floating-point atomic | P0020R6 ||
| Synchronized buffered (std::basic_osyncstream) | P0053R7 ||
| constexpr for \<algorithm> and \<utility> | P0202R3 ||
| More constexpr for \<complex> | P0415R1 ||
| Make std::memory_order a scoped enumeration | P0439R0 ||
| String prefix and suffix checking: string(_view) ::starts_with/ends_with | P0457R2 ||
| Library support for operator<=> \<compare> | P0768R1 ||
| std::remove_cvref | P0550R2 |hamon::remove_cvrefを定義|済|
| [[nodiscard]] in the standard library | P0600R1 ||
| Using std::move in numeric algorithms | P0616R0 ||
| Utility to convert a pointer to a raw pointer | P0653R2 ||
| Atomic std::shared_ptr and std::weak_ptr | P0718R2 ||
| std::span | P0122R7 |hamon::spanを定義|済|
| Calendar and timezone | P0355R7 ||
| \<version> | P0754R2 ||
| Comparing unordered containers | P0809R0 ||
| ConstexprIterator requirements | P0858R0 ||
| std::basic_string::reserve() should not shrink | P0966R1 ||
| Atomic Compare-And-Exchange with padding bits | P0528R3 ||
| std::atomic_ref | P0019R8 ||
| contains() member function of associative containers, e.g. std::map::contains() | P0458R2 ||
| DR: Guaranteed copy elision for piecewise construction | P0475R1 ||
| std::bit_cast() | P0476R2 |hamon::bit_castを定義|済|
| Integral power-of-2 operations:std::bit_ceil(), std::bit_floor(), std::bit_width(), std::has_single_bit()| P0556R3 P1956R1 |hamon::bit_ceil, hamon::bit_floor, hamon::bit_width, hamon::has_single_bit を定義|済|
| Improving the return value of erase-like algorithms | P0646R1 ||
| std::destroying_delete | P0722R3 ||
| std::is_nothrow_convertible | P0758R1 |hamon::is_nothrow_convertibleを定義|済|
| Add std::shift_left/right to \<algorithm> | P0769R2 |hamon::shift_left, hamon::shift_right を定義|済|
| Constexpr for std::swap() and swap related functions | P0879R0 ||
| std::type_identity | P0887R1 |hamon::type_identityを定義|済|
| Concepts library | P0898R3 ||
| constexpr comparison operators for std::array | P1023R0 ||
| std::unwrap_ref_decay and std::unwrap_reference | P0318R1 |hamon::unwrap_ref_decay, hamon::unwrap_reference を定義|済|
| std::bind_front() | P0356R5 ||
| std::reference_wrapper for incomplete types | P0357R3 |hamon::reference_wrapperを定義|済|
| Fixing operator>>(basic_istream&, CharT*) | P0487R1 ||
| Library support for char8_t | P0482R6 ||
| Utility functions to implement uses-allocator construction | P0591R4 ||
| DR: std::variant and std::optional should propagate copy/move triviality | P0602R4 ||
| A sane std::variant converting constructor | P0608R3 ||
| std::function's move constructor should be noexcept | P0771R1 ||
| The One Ranges Proposal | P0896R4 ||
| Heterogeneous lookup for unordered containers | P0919R3 P1690R1 ||
| \<chrono> zero(), min(), and max() should be noexcept | P0972R0 ||
| constexpr in std::pointer_traits | P1006R1 ||
| std::assume_aligned() | P1007R3 ||
| Smart pointer creation with default initialization (e.g. make_unique_for_overwrite) | P1020R1 P1973R1 ||
| Misc constexpr bits | P1032R1 ||
| Remove comparison operators of std::span | P1085R2 |hamon::spanを定義|済|
| Make stateful allocator propagation more consistent for operator+(basic_string) | P1165R1 ||
| Consistent container erasure, e.g. std::erase(std::vector), or std::erase_if(std::map) | P1209R0 P1115R3 ||
| Standard library header units | P1502R1 ||
| polymorphic_allocator<> as a vocabulary type | P0339R6 ||
| std::execution::unseq | P1001R2 ||
| std::lerp() and std::midpoint() | P0811R3 |hamon::lerp, hamon::midpoint を定義|済|
| Usability enhancements for std::span | P1024R3 |hamon::spanを定義|済|
| DR: Make create_directory() intuitive | P1164R1 ||
| std::ssize() and unsigned extent for std::span | P1227R2 |hamon::ssizeを定義|
| Traits for (un)bounded arrays | P1357R1 |hamon::is_bounded_array, hamon::is_unbounded_arrayを定義|済|
| std::to_array() | P0325R4 |hamon::to_arrayを定義|済|
| Efficient access to std::basic_stringbuf’s buffer | P0408R7 ||
| Layout-compatibility and pointer-interconvertibility traits | P0466R5 |hamon::is_layout_compatible, hamon::is_pointer_interconvertible_base_of, hamon::is_pointer_interconvertible_with_class, hamon::is_corresponding_member を定義|済|
| Bit operations: std::rotl(), rotr(), countl_zero(), countl_one(), countr_zero(), countr_one(), popcount() | P0553R4 |hamon::rotl, hamon::rotr, hamon::countl_zero, hamon::countl_one, hamon::countr_zero, hamon::countr_one, hamon::popcount を定義|済|
| Mathematical constants | P0631R8 |numbersライブラリを追加|済|
| Text formatting | P0645R10 | |
| std::stop_token and std::jthread | P0660R10 ||
| constexpr std::allocator and related utilities | P0784R7 ||
| constexpr std::string | P0980R1 ||
| constexpr std::vector | P1004R2 ||
| Input range adaptors | P1035R7 ||
| constexpr std::invoke() and related utilities | P1065R2 ||
| Atomic waiting and notifying, std::counting_semaphore, std::latch and std::barrier | P1135R6 ||
| std::source_location | P1208R6 ||
| Adding <=> to the standard library | P1614R2 ||
| constexpr default constructor of std::atomic and std::atomic_flag | P0883R2 ||
| constexpr for numeric algorithms | P1645R1 ||
| Safe integral comparisons | P0586R2 |hamon::cmp_equal, hamon::cmp_not_equal, hamon::cmp_less, hamon::cmp_greater, hamon::cmp_less_equal, hamon::cmp_greater_equal, hamon::in_range を定義|済|
