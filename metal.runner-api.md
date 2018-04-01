# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter__impl_8hpp_1a80ac0ebc95e09dd5d1eabd10d4037446)            | 
`define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#gdb_2process_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446)            | 
`define `[`__assume`](#frame__impl_8cpp_1a8438faf28b451445085aaf82ba48c00e)            | 
`define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446)            | 
`define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter2_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446)            | 
`define `[`__assume`](#output_8cpp_1afabb171b0c3e570f4d70798f68784502)            | 
`public BOOST_SYMBOL_EXPORT void `[`metal_dbg_setup_bps`](#plugin_8hpp_1adc698561e0438e28e5277b0cc0f8e306)`(std::vector< std::unique_ptr< `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` >> & bps)`            | This function is the central function needed to provide a break-point plugin.
`public BOOST_SYMBOL_EXPORT void `[`metal_dbg_setup_options`](#plugin_8hpp_1ae47976fd584ac686d96c7ced51a60954)`(boost::program_options::options_description & po)`            | This function can be used to add program options for the plugin.
`namespace `[`metal::debug`](#namespacemetal_1_1debug) | 
`namespace `[`metal::gdb`](#namespacemetal_1_1gdb) | 
`namespace `[`metal::gdb::mi2`](#namespacemetal_1_1gdb_1_1mi2) | 
`namespace `[`metal::gdb::mi2::parser`](#namespacemetal_1_1gdb_1_1mi2_1_1parser) | 

## Members

#### `define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter__impl_8hpp_1a80ac0ebc95e09dd5d1eabd10d4037446) 

#### `define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#gdb_2process_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446) 

#### `define `[`__assume`](#frame__impl_8cpp_1a8438faf28b451445085aaf82ba48c00e) 

#### `define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446) 

#### `define `[`BOOST_COROUTINE_NO_DEPRECATION_WARNING`](#interpreter2_8cpp_1a80ac0ebc95e09dd5d1eabd10d4037446) 

#### `define `[`__assume`](#output_8cpp_1afabb171b0c3e570f4d70798f68784502) 

#### `public BOOST_SYMBOL_EXPORT void `[`metal_dbg_setup_bps`](#plugin_8hpp_1adc698561e0438e28e5277b0cc0f8e306)`(std::vector< std::unique_ptr< `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` >> & bps)` 

This function is the central function needed to provide a break-point plugin.

#### `public BOOST_SYMBOL_EXPORT void `[`metal_dbg_setup_options`](#plugin_8hpp_1ae47976fd584ac686d96c7ced51a60954)`(boost::program_options::options_description & po)` 

This function can be used to add program options for the plugin.

# namespace `metal::debug` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point) | This class is used to implement a [break_point](#classmetal_1_1debug_1_1break__point), i.e. is inherited by an implementation.
`class `[`metal::debug::interpreter`](#classmetal_1_1debug_1_1interpreter) | 
`class `[`metal::debug::interpreter_impl`](#classmetal_1_1debug_1_1interpreter__impl) | 
`class `[`metal::debug::process`](#classmetal_1_1debug_1_1process) | 
`struct `[`metal::debug::address_info`](#structmetal_1_1debug_1_1address__info) | �nformation about a certain address in the program, i.e in source code.
`struct `[`metal::debug::arg`](#structmetal_1_1debug_1_1arg) | This type represents an argument passed to a function. It inherits var and adds the parameter identifier.
`struct `[`metal::debug::backtrace_elem`](#structmetal_1_1debug_1_1backtrace__elem) | This class represents an entry in the backtrace.
`struct `[`metal::debug::cstring_t`](#structmetal_1_1debug_1_1cstring__t) | This function represents a null-terminated string in gdb. Gdb can add a display for a c-string if a char* is passed to a function.
`struct `[`metal::debug::frame`](#structmetal_1_1debug_1_1frame) | This class represents a stackframe. A stackframe let's you examine the stack in gdb. A reference to the frame will be passed to the break-point implementation on invocation.
`struct `[`metal::debug::interpreter_error`](#structmetal_1_1debug_1_1interpreter__error) | 
`struct `[`metal::debug::location`](#structmetal_1_1debug_1_1location) | Simple structure representing a location in code.
`struct `[`metal::debug::var`](#structmetal_1_1debug_1_1var) | This type represents a variable in gdb, as given by [frame::print](#structmetal_1_1debug_1_1frame_1a07ac0bfc96b351fe94b484e3505ef08a) or [frame::call](#structmetal_1_1debug_1_1frame_1a75f34e66f5c9e3eb2979afe27fee0915).

# class `metal::debug::break_point` 

This class is used to implement a [break_point](#classmetal_1_1debug_1_1break__point), i.e. is inherited by an implementation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline const std::string & `[`identifier`](#classmetal_1_1debug_1_1break__point_1a38643587f95d942d88986d17c4e8586f)`() const` | Returns the identifier string, either the functions name or the location.
`public inline const boost::optional< std::string > & `[`condition`](#classmetal_1_1debug_1_1break__point_1ad63038af13d20ca1e2a7cfa135975b5c)`()` | Return the condition of the breakpoint.
`public inline  `[`break_point`](#classmetal_1_1debug_1_1break__point_1a65b6e02164b3b8deefc4a86af18164cd)`(const std::string & func_name)` | Construct the breakpoint from a function identifier. The function signature can either be the pure name of the function, which will yield several breakpoints or you can be an explicit overload.
`public inline  `[`break_point`](#classmetal_1_1debug_1_1break__point_1a890f2fbad56923725f2f616404c1c46b)`(const std::string & file_name,std::size_t line)` | Construct a breakpoint from a location in source-code.
`public void `[`invoke`](#classmetal_1_1debug_1_1break__point_1a67114a7143d541010457d27c05be51a3)`(`[`frame`](#structmetal_1_1debug_1_1frame)` & fr,const std::string & file,int line)` | This function will be called when the breakpoint is reached.
`public inline virtual void `[`set_at`](#classmetal_1_1debug_1_1break__point_1aea9e13e3dc4ff7ee6b3ec383d9826b07)`(std::uint64_t addr,const std::string & file,int line)` | This function is called when the breakpoint is set once. It is meant to be overridden, this functions is empty.
`public inline virtual void `[`set_multiple`](#classmetal_1_1debug_1_1break__point_1ada668eef29df657f149dc56ead3688bd)`(std::uint64_t addr,std::string & name,int cnt)` | This function is called when the breakpoint is set multiple times. It is meant to be overridden, this functions is empty.
`public inline virtual void `[`set_not_found`](#classmetal_1_1debug_1_1break__point_1a5d5ce162f502a14549cbd763c146d38c)`()` | This function is called when the breakpoint target could not be found. It is meant to be overridden, this functions is empty.
`public inline void `[`set_condition`](#classmetal_1_1debug_1_1break__point_1a7a21e24083efe92da855eeca6de79aa0)`(const std::string & condition)` | Add a condition for this breakpoint.
`public virtual  `[`~break_point`](#classmetal_1_1debug_1_1break__point_1a16200db0dfcae47a5be985081bd0c558)`() = default` | Destructor.

## Members

#### `public inline const std::string & `[`identifier`](#classmetal_1_1debug_1_1break__point_1a38643587f95d942d88986d17c4e8586f)`() const` 

Returns the identifier string, either the functions name or the location.

#### `public inline const boost::optional< std::string > & `[`condition`](#classmetal_1_1debug_1_1break__point_1ad63038af13d20ca1e2a7cfa135975b5c)`()` 

Return the condition of the breakpoint.

#### `public inline  `[`break_point`](#classmetal_1_1debug_1_1break__point_1a65b6e02164b3b8deefc4a86af18164cd)`(const std::string & func_name)` 

Construct the breakpoint from a function identifier. The function signature can either be the pure name of the function, which will yield several breakpoints or you can be an explicit overload.

If you want to define the overload, the full type names must be used, not the aliases. E.g. for function `void foo(std::string &);` func_name must be `foo(std::basic_string<char, std::char_traits<char>, std::allocator<char>>&)`.

#### Parameters
* `func_name` The Identifier.

#### `public inline  `[`break_point`](#classmetal_1_1debug_1_1break__point_1a890f2fbad56923725f2f616404c1c46b)`(const std::string & file_name,std::size_t line)` 

Construct a breakpoint from a location in source-code.

#### Parameters
* `file_name` The name of the source file. 

* `line` The line of the breakpoint in the source file

#### `public void `[`invoke`](#classmetal_1_1debug_1_1break__point_1a67114a7143d541010457d27c05be51a3)`(`[`frame`](#structmetal_1_1debug_1_1frame)` & fr,const std::string & file,int line)` 

This function will be called when the breakpoint is reached.

#### Parameters
* `fr` The data frame of the breakpoint. 

* `file` The file the breakpoint is in. 

* `line` The line in the file.

#### `public inline virtual void `[`set_at`](#classmetal_1_1debug_1_1break__point_1aea9e13e3dc4ff7ee6b3ec383d9826b07)`(std::uint64_t addr,const std::string & file,int line)` 

This function is called when the breakpoint is set once. It is meant to be overridden, this functions is empty.

#### Parameters
* `addr` The address of the location in the binary 

* `file` The file the breakpoint is in 

* `line` The line of the breakpoint in the file.

#### `public inline virtual void `[`set_multiple`](#classmetal_1_1debug_1_1break__point_1ada668eef29df657f149dc56ead3688bd)`(std::uint64_t addr,std::string & name,int cnt)` 

This function is called when the breakpoint is set multiple times. It is meant to be overridden, this functions is empty.

#### Parameters
* `addr` The address of the location in the binary. 

* `name` The name of the breakpoint. 

* `cnt` Number of breakpoints set.

#### `public inline virtual void `[`set_not_found`](#classmetal_1_1debug_1_1break__point_1a5d5ce162f502a14549cbd763c146d38c)`()` 

This function is called when the breakpoint target could not be found. It is meant to be overridden, this functions is empty.

#### `public inline void `[`set_condition`](#classmetal_1_1debug_1_1break__point_1a7a21e24083efe92da855eeca6de79aa0)`(const std::string & condition)` 

Add a condition for this breakpoint.

#### Parameters
* `condition` A code snippet for the breakpoint condition.

#### `public virtual  `[`~break_point`](#classmetal_1_1debug_1_1break__point_1a16200db0dfcae47a5be985081bd0c558)`() = default` 

Destructor.

# class `metal::debug::interpreter` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`interpreter`](#classmetal_1_1debug_1_1interpreter_1a204004507d682cd6ece67d4d48a53608)`() = default` | 
`public virtual  `[`~interpreter`](#classmetal_1_1debug_1_1interpreter_1ac32c906f673711d7a19e9d79e64daaf5)`() = default` | 

## Members

#### `public  `[`interpreter`](#classmetal_1_1debug_1_1interpreter_1a204004507d682cd6ece67d4d48a53608)`() = default` 

#### `public virtual  `[`~interpreter`](#classmetal_1_1debug_1_1interpreter_1ac32c906f673711d7a19e9d79e64daaf5)`() = default` 

# class `metal::debug::interpreter_impl` 

```
class metal::debug::interpreter_impl
  : public metal::debug::interpreter
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`enable_debug`](#classmetal_1_1debug_1_1interpreter__impl_1adb24274a1e7561724604230ba7b2a579)`()` | 
`public inline  `[`interpreter_impl`](#classmetal_1_1debug_1_1interpreter__impl_1a3da685071a6cb91557f197f284f2e126)`(boost::process::async_pipe & out,boost::process::async_pipe & in,boost::asio::yield_context & yield_,std::ostream & fwd)` | 
`public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a686f1f23d6db1c36cc79f933f2cabb1c)`(const std::string & in,char delim)` | 
`public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a15be10186bbc7329fffcfe66a04ffd7b)`(const std::string & in,const std::string & delim)` | 
`public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a212e4aaa3636eb8d927378845611d2b0)`(const std::string & in,const boost::regex & expr)` | 
`public virtual  `[`~interpreter_impl`](#classmetal_1_1debug_1_1interpreter__impl_1ae71c4794eb7772c79dd100631f57f15b)`() = default` | 
`protected boost::process::async_pipe & `[`_out`](#classmetal_1_1debug_1_1interpreter__impl_1a08bfe1f728ad5d8a81045c71559dc624) | 
`protected boost::process::async_pipe & `[`_in`](#classmetal_1_1debug_1_1interpreter__impl_1a0b72b4e6357354c771d6e439f7828f0c) | 
`protected boost::asio::streambuf `[`_out_buf`](#classmetal_1_1debug_1_1interpreter__impl_1a2c0c5969641db3055faaf6903c61ce65) | 
`protected std::string `[`_in_buf`](#classmetal_1_1debug_1_1interpreter__impl_1a54988177fc8a30314e3479eb147eb8d9) | 
`protected boost::asio::yield_context & `[`_yield`](#classmetal_1_1debug_1_1interpreter__impl_1a538868cac22a05ff81b9e1de8007123d) | 
`protected std::ostream & `[`_fwd`](#classmetal_1_1debug_1_1interpreter__impl_1abb854614818d4eaccb81494a541734ec) | 
`protected bool `[`_debug`](#classmetal_1_1debug_1_1interpreter__impl_1ac0d067655e6845840ffee8918cab558a) | 

## Members

#### `public inline void `[`enable_debug`](#classmetal_1_1debug_1_1interpreter__impl_1adb24274a1e7561724604230ba7b2a579)`()` 

#### `public inline  `[`interpreter_impl`](#classmetal_1_1debug_1_1interpreter__impl_1a3da685071a6cb91557f197f284f2e126)`(boost::process::async_pipe & out,boost::process::async_pipe & in,boost::asio::yield_context & yield_,std::ostream & fwd)` 

#### `public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a686f1f23d6db1c36cc79f933f2cabb1c)`(const std::string & in,char delim)` 

#### `public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a15be10186bbc7329fffcfe66a04ffd7b)`(const std::string & in,const std::string & delim)` 

#### `public std::vector< std::string > `[`communicate`](#classmetal_1_1debug_1_1interpreter__impl_1a212e4aaa3636eb8d927378845611d2b0)`(const std::string & in,const boost::regex & expr)` 

#### `public virtual  `[`~interpreter_impl`](#classmetal_1_1debug_1_1interpreter__impl_1ae71c4794eb7772c79dd100631f57f15b)`() = default` 

#### `protected boost::process::async_pipe & `[`_out`](#classmetal_1_1debug_1_1interpreter__impl_1a08bfe1f728ad5d8a81045c71559dc624) 

#### `protected boost::process::async_pipe & `[`_in`](#classmetal_1_1debug_1_1interpreter__impl_1a0b72b4e6357354c771d6e439f7828f0c) 

#### `protected boost::asio::streambuf `[`_out_buf`](#classmetal_1_1debug_1_1interpreter__impl_1a2c0c5969641db3055faaf6903c61ce65) 

#### `protected std::string `[`_in_buf`](#classmetal_1_1debug_1_1interpreter__impl_1a54988177fc8a30314e3479eb147eb8d9) 

#### `protected boost::asio::yield_context & `[`_yield`](#classmetal_1_1debug_1_1interpreter__impl_1a538868cac22a05ff81b9e1de8007123d) 

#### `protected std::ostream & `[`_fwd`](#classmetal_1_1debug_1_1interpreter__impl_1abb854614818d4eaccb81494a541734ec) 

#### `protected bool `[`_debug`](#classmetal_1_1debug_1_1interpreter__impl_1ac0d067655e6845840ffee8918cab558a) 

# class `metal::debug::process` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline void `[`set_init_script`](#classmetal_1_1debug_1_1process_1a9f919e3d2dadc9edc774560b2966bd80)`(std::vector< std::string > && init_scripts)` | 
`public inline void `[`set_init_scripts`](#classmetal_1_1debug_1_1process_1ad91b1fb4be2ec8b0f849b3f9e7710c45)`(const std::vector< std::string > & init_scripts)` | 
`public inline bool `[`running`](#classmetal_1_1debug_1_1process_1ac14258312640260cd7f86e2488d33b53)`()` | 
`public inline void `[`set_exit`](#classmetal_1_1debug_1_1process_1a6054e42b80962d6587582146d9111d81)`(int code)` | 
`public inline void `[`set_program`](#classmetal_1_1debug_1_1process_1aa55a91b5936890e543eaffc7dcd57557)`(const std::string & program)` | 
`public inline void `[`set_args`](#classmetal_1_1debug_1_1process_1a08e1ac6df03ecd9c1bc360e45e17036d)`(const std::vector< std::string > & args)` | 
`public inline void `[`set_remote`](#classmetal_1_1debug_1_1process_1a8ea5012b493b87b55eefe972f7a9a84a)`(const std::string & remote)` | 
`public inline void `[`enable_debug`](#classmetal_1_1debug_1_1process_1ac8be2363cae96d14f7be8ef4b467dff0)`()` | 
`public inline std::ostream & `[`log`](#classmetal_1_1debug_1_1process_1a157a7e6e5dde646e135bca1b325fa5a5)`()` | 
`public  `[`process`](#classmetal_1_1debug_1_1process_1a88db4bc2bfa8d2be67addcb5198f5fa6)`(const boost::filesystem::path & gdb,const std::string & exe,const std::vector< std::string > & args)` | 
`public virtual  `[`~process`](#classmetal_1_1debug_1_1process_1a5020e0ca8aa97b834c70d1db2905fa79)`() = default` | 
`public inline int `[`exit_code`](#classmetal_1_1debug_1_1process_1a160126cd979f378ccd30f76f7ae200e5)`()` | 
`public inline void `[`set_log`](#classmetal_1_1debug_1_1process_1a94fd892188fee13ae1f81bc528d32b6c)`(const std::string & name)` | 
`public inline void `[`set_timeout`](#classmetal_1_1debug_1_1process_1af2410cefbd812543a8ad09eb2aa0f7f7)`(int value)` | 
`public inline void `[`add_break_point`](#classmetal_1_1debug_1_1process_1ab56cc8fe7395a0dbc3e5f41cb56053fa)`(std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` > && ptr)` | 
`public inline void `[`add_break_points`](#classmetal_1_1debug_1_1process_1a4f42c9d8a7b28e9c9da794500924fc7e)`(std::vector< std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` >> && ptrs)` | 
`public virtual void `[`run`](#classmetal_1_1debug_1_1process_1ab461d556c803dc09fabfa547198531ca)`()` | 
`protected bool `[`_enable_debug`](#classmetal_1_1debug_1_1process_1aa1f2e416c32ea7373559c7c1a36993b2) | 
`protected int `[`_time_out`](#classmetal_1_1debug_1_1process_1ac3c4966147a9f81751bd35cd6797d03b) | 
`protected int `[`_exit_code`](#classmetal_1_1debug_1_1process_1a09475994e4e304ccf1b44a060bf1100e) | 
`protected std::ofstream `[`_log`](#classmetal_1_1debug_1_1process_1a68a343aab4b31d7eb01d1f5018f83718) | 
`protected boost::asio::io_service `[`_io_service`](#classmetal_1_1debug_1_1process_1a92529b74de0f942f4767e1ebdb89add4) | 
`protected boost::asio::deadline_timer `[`_timer`](#classmetal_1_1debug_1_1process_1a5283bdd8d93e308dfa5ba7a3799c706c) | 
`protected boost::process::async_pipe `[`_out`](#classmetal_1_1debug_1_1process_1a72692c05c445a1a2206c70465ee3708b) | 
`protected boost::process::async_pipe `[`_in`](#classmetal_1_1debug_1_1process_1aa14ddd6053acd8dcb5936defecc8db81) | 
`protected boost::process::async_pipe `[`_err`](#classmetal_1_1debug_1_1process_1aef094a5af3b6686a085e89c49a28f32b) | 
`protected boost::asio::streambuf `[`_err_buf`](#classmetal_1_1debug_1_1process_1a03a87fc8f3b1cf12716126fe574c9bb6) | 
`protected boost::asio::streambuf `[`_out_buf`](#classmetal_1_1debug_1_1process_1a13550e92d54c341146e6befafcc8cb66) | 
`protected boost::process::child `[`_child`](#classmetal_1_1debug_1_1process_1a43ee2b13504e27897107eb6f2d276fcb) | 
`protected std::string `[`_remote`](#classmetal_1_1debug_1_1process_1af7d5a00f1e1f376d0dc7b1d2ede1def7) | 
`protected std::string `[`_program`](#classmetal_1_1debug_1_1process_1a49f58dd743ed2c6877e921660de6a37b) | 
`protected std::vector< std::string > `[`_init_scripts`](#classmetal_1_1debug_1_1process_1a41d3e7e553e3c99651b2e11021d7738b) | 
`protected int `[`_pid`](#classmetal_1_1debug_1_1process_1a4ec9469ceb399fa5c083f5328344517b) | 
`protected std::vector< std::uint64_t > `[`_thread_id`](#classmetal_1_1debug_1_1process_1a8dc2b5ac4ade44c800cc8adffb5a7611) | 
`protected std::vector< std::string > `[`_args`](#classmetal_1_1debug_1_1process_1abd663d14c675ed2f1e5e320700a58d32) | 
`protected std::vector< std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` > > `[`_break_points`](#classmetal_1_1debug_1_1process_1ab72a2dbcb4bd581a09686674cd3d41e8) | 
`protected bool `[`_exited`](#classmetal_1_1debug_1_1process_1a3377b9944fcf5a8bdd7637814ba48d6b) | 
`protected void `[`_set_timer`](#classmetal_1_1debug_1_1process_1aa34b768100e550f388bdbf62f7e50eeb)`()` | 
`protected inline virtual void `[`_terminate`](#classmetal_1_1debug_1_1process_1a520f7ccbd3100c385b94c8e664f95152)`()` | 
`protected void `[`_run_impl`](#classmetal_1_1debug_1_1process_1a00b9d4d97d45fa46b3e106e652593aa7)`(boost::asio::yield_context & yield)` | 

## Members

#### `public inline void `[`set_init_script`](#classmetal_1_1debug_1_1process_1a9f919e3d2dadc9edc774560b2966bd80)`(std::vector< std::string > && init_scripts)` 

#### `public inline void `[`set_init_scripts`](#classmetal_1_1debug_1_1process_1ad91b1fb4be2ec8b0f849b3f9e7710c45)`(const std::vector< std::string > & init_scripts)` 

#### `public inline bool `[`running`](#classmetal_1_1debug_1_1process_1ac14258312640260cd7f86e2488d33b53)`()` 

#### `public inline void `[`set_exit`](#classmetal_1_1debug_1_1process_1a6054e42b80962d6587582146d9111d81)`(int code)` 

#### `public inline void `[`set_program`](#classmetal_1_1debug_1_1process_1aa55a91b5936890e543eaffc7dcd57557)`(const std::string & program)` 

#### `public inline void `[`set_args`](#classmetal_1_1debug_1_1process_1a08e1ac6df03ecd9c1bc360e45e17036d)`(const std::vector< std::string > & args)` 

#### `public inline void `[`set_remote`](#classmetal_1_1debug_1_1process_1a8ea5012b493b87b55eefe972f7a9a84a)`(const std::string & remote)` 

#### `public inline void `[`enable_debug`](#classmetal_1_1debug_1_1process_1ac8be2363cae96d14f7be8ef4b467dff0)`()` 

#### `public inline std::ostream & `[`log`](#classmetal_1_1debug_1_1process_1a157a7e6e5dde646e135bca1b325fa5a5)`()` 

#### `public  `[`process`](#classmetal_1_1debug_1_1process_1a88db4bc2bfa8d2be67addcb5198f5fa6)`(const boost::filesystem::path & gdb,const std::string & exe,const std::vector< std::string > & args)` 

#### `public virtual  `[`~process`](#classmetal_1_1debug_1_1process_1a5020e0ca8aa97b834c70d1db2905fa79)`() = default` 

#### `public inline int `[`exit_code`](#classmetal_1_1debug_1_1process_1a160126cd979f378ccd30f76f7ae200e5)`()` 

#### `public inline void `[`set_log`](#classmetal_1_1debug_1_1process_1a94fd892188fee13ae1f81bc528d32b6c)`(const std::string & name)` 

#### `public inline void `[`set_timeout`](#classmetal_1_1debug_1_1process_1af2410cefbd812543a8ad09eb2aa0f7f7)`(int value)` 

#### `public inline void `[`add_break_point`](#classmetal_1_1debug_1_1process_1ab56cc8fe7395a0dbc3e5f41cb56053fa)`(std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` > && ptr)` 

#### `public inline void `[`add_break_points`](#classmetal_1_1debug_1_1process_1a4f42c9d8a7b28e9c9da794500924fc7e)`(std::vector< std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` >> && ptrs)` 

#### `public virtual void `[`run`](#classmetal_1_1debug_1_1process_1ab461d556c803dc09fabfa547198531ca)`()` 

#### `protected bool `[`_enable_debug`](#classmetal_1_1debug_1_1process_1aa1f2e416c32ea7373559c7c1a36993b2) 

#### `protected int `[`_time_out`](#classmetal_1_1debug_1_1process_1ac3c4966147a9f81751bd35cd6797d03b) 

#### `protected int `[`_exit_code`](#classmetal_1_1debug_1_1process_1a09475994e4e304ccf1b44a060bf1100e) 

#### `protected std::ofstream `[`_log`](#classmetal_1_1debug_1_1process_1a68a343aab4b31d7eb01d1f5018f83718) 

#### `protected boost::asio::io_service `[`_io_service`](#classmetal_1_1debug_1_1process_1a92529b74de0f942f4767e1ebdb89add4) 

#### `protected boost::asio::deadline_timer `[`_timer`](#classmetal_1_1debug_1_1process_1a5283bdd8d93e308dfa5ba7a3799c706c) 

#### `protected boost::process::async_pipe `[`_out`](#classmetal_1_1debug_1_1process_1a72692c05c445a1a2206c70465ee3708b) 

#### `protected boost::process::async_pipe `[`_in`](#classmetal_1_1debug_1_1process_1aa14ddd6053acd8dcb5936defecc8db81) 

#### `protected boost::process::async_pipe `[`_err`](#classmetal_1_1debug_1_1process_1aef094a5af3b6686a085e89c49a28f32b) 

#### `protected boost::asio::streambuf `[`_err_buf`](#classmetal_1_1debug_1_1process_1a03a87fc8f3b1cf12716126fe574c9bb6) 

#### `protected boost::asio::streambuf `[`_out_buf`](#classmetal_1_1debug_1_1process_1a13550e92d54c341146e6befafcc8cb66) 

#### `protected boost::process::child `[`_child`](#classmetal_1_1debug_1_1process_1a43ee2b13504e27897107eb6f2d276fcb) 

#### `protected std::string `[`_remote`](#classmetal_1_1debug_1_1process_1af7d5a00f1e1f376d0dc7b1d2ede1def7) 

#### `protected std::string `[`_program`](#classmetal_1_1debug_1_1process_1a49f58dd743ed2c6877e921660de6a37b) 

#### `protected std::vector< std::string > `[`_init_scripts`](#classmetal_1_1debug_1_1process_1a41d3e7e553e3c99651b2e11021d7738b) 

#### `protected int `[`_pid`](#classmetal_1_1debug_1_1process_1a4ec9469ceb399fa5c083f5328344517b) 

#### `protected std::vector< std::uint64_t > `[`_thread_id`](#classmetal_1_1debug_1_1process_1a8dc2b5ac4ade44c800cc8adffb5a7611) 

#### `protected std::vector< std::string > `[`_args`](#classmetal_1_1debug_1_1process_1abd663d14c675ed2f1e5e320700a58d32) 

#### `protected std::vector< std::unique_ptr< `[`break_point`](#classmetal_1_1debug_1_1break__point)` > > `[`_break_points`](#classmetal_1_1debug_1_1process_1ab72a2dbcb4bd581a09686674cd3d41e8) 

#### `protected bool `[`_exited`](#classmetal_1_1debug_1_1process_1a3377b9944fcf5a8bdd7637814ba48d6b) 

#### `protected void `[`_set_timer`](#classmetal_1_1debug_1_1process_1aa34b768100e550f388bdbf62f7e50eeb)`()` 

#### `protected inline virtual void `[`_terminate`](#classmetal_1_1debug_1_1process_1a520f7ccbd3100c385b94c8e664f95152)`()` 

#### `protected void `[`_run_impl`](#classmetal_1_1debug_1_1process_1a00b9d4d97d45fa46b3e106e652593aa7)`(boost::asio::yield_context & yield)` 

# struct `metal::debug::address_info` 

�nformation about a certain address in the program, i.e in source code.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`file`](#structmetal_1_1debug_1_1address__info_1a6e0f6a56b62ad19b3d370aa7dbbbf3e0) | The name of the file the code was generated from.
`public std::size_t `[`line`](#structmetal_1_1debug_1_1address__info_1a2b899f4ff21e6798bffc34f427ad3699) | The line in the file.
`public boost::optional< std::string > `[`full_name`](#structmetal_1_1debug_1_1address__info_1a5b8028c4f3e999e553ef6fdbffae689d) | The absolute path of the file.
`public boost::optional< std::string > `[`function`](#structmetal_1_1debug_1_1address__info_1a33b5879f761ba4c503f49b22852bb903) | The function this piece of code is part of.
`public boost::optional< std::uint64_t > `[`offset`](#structmetal_1_1debug_1_1address__info_1afcc50594e3b1a6bfc48b918e1e0842c3) | The offset in the containing function, if available.

## Members

#### `public std::string `[`file`](#structmetal_1_1debug_1_1address__info_1a6e0f6a56b62ad19b3d370aa7dbbbf3e0) 

The name of the file the code was generated from.

#### `public std::size_t `[`line`](#structmetal_1_1debug_1_1address__info_1a2b899f4ff21e6798bffc34f427ad3699) 

The line in the file.

#### `public boost::optional< std::string > `[`full_name`](#structmetal_1_1debug_1_1address__info_1a5b8028c4f3e999e553ef6fdbffae689d) 

The absolute path of the file.

#### `public boost::optional< std::string > `[`function`](#structmetal_1_1debug_1_1address__info_1a33b5879f761ba4c503f49b22852bb903) 

The function this piece of code is part of.

#### `public boost::optional< std::uint64_t > `[`offset`](#structmetal_1_1debug_1_1address__info_1afcc50594e3b1a6bfc48b918e1e0842c3) 

The offset in the containing function, if available.

# struct `metal::debug::arg` 

```
struct metal::debug::arg
  : public metal::debug::var
```  

This type represents an argument passed to a function. It inherits var and adds the parameter identifier.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`id`](#structmetal_1_1debug_1_1arg_1aabef8de1bb345d606a0540ec8999e6da) | The identifier of the parameter.

## Members

#### `public std::string `[`id`](#structmetal_1_1debug_1_1arg_1aabef8de1bb345d606a0540ec8999e6da) 

The identifier of the parameter.

# struct `metal::debug::backtrace_elem` 

This class represents an entry in the backtrace.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`cnt`](#structmetal_1_1debug_1_1backtrace__elem_1a63b176f655b4a28f7848bf88805287ea) | The position in the backtrace.
`public boost::optional< std::uint64_t > `[`addr`](#structmetal_1_1debug_1_1backtrace__elem_1aff7358b062ef416ff5e7394803b7610d) | Gives the position the functions.
`public std::string `[`func`](#structmetal_1_1debug_1_1backtrace__elem_1a31b873e5538bd1974f5ffc8267f4a79c) | The name of the functions.
`public `[`location`](#structmetal_1_1debug_1_1location)` `[`loc`](#structmetal_1_1debug_1_1backtrace__elem_1af51a0c869ce0c237b95dd45b3e792cbb) | Location of the function called.

## Members

#### `public int `[`cnt`](#structmetal_1_1debug_1_1backtrace__elem_1a63b176f655b4a28f7848bf88805287ea) 

The position in the backtrace.

#### `public boost::optional< std::uint64_t > `[`addr`](#structmetal_1_1debug_1_1backtrace__elem_1aff7358b062ef416ff5e7394803b7610d) 

Gives the position the functions.

#### `public std::string `[`func`](#structmetal_1_1debug_1_1backtrace__elem_1a31b873e5538bd1974f5ffc8267f4a79c) 

The name of the functions.

#### `public `[`location`](#structmetal_1_1debug_1_1location)` `[`loc`](#structmetal_1_1debug_1_1backtrace__elem_1af51a0c869ce0c237b95dd45b3e792cbb) 

Location of the function called.

# struct `metal::debug::cstring_t` 

This function represents a null-terminated string in gdb. Gdb can add a display for a c-string if a char* is passed to a function.

GDB can shorten the string and add an ellipsis at the end.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`value`](#structmetal_1_1debug_1_1cstring__t_1a0d532e3f4947252e92303df45df52274) | 
`public bool `[`ellipsis`](#structmetal_1_1debug_1_1cstring__t_1a4a88a8c2e0ef74a46408f85b360c132d) | The cstring value extracted from the gdb output.

## Members

#### `public std::string `[`value`](#structmetal_1_1debug_1_1cstring__t_1a0d532e3f4947252e92303df45df52274) 

#### `public bool `[`ellipsis`](#structmetal_1_1debug_1_1cstring__t_1a4a88a8c2e0ef74a46408f85b360c132d) 

The cstring value extracted from the gdb output.

# struct `metal::debug::frame` 

This class represents a stackframe. A stackframe let's you examine the stack in gdb. A reference to the frame will be passed to the break-point implementation on invocation.

For more details have a look at [the gdb documentation](http://ftp.gnu.org/old-gnu/Manuals/gdb/html_chapter/gdb_7.html).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline const std::string & `[`id`](#structmetal_1_1debug_1_1frame_1a8bb2ce05fca25dc45d96e51014bccf72)`() const` | Get the id of the current frame.
`public inline const std::vector< `[`arg`](#structmetal_1_1debug_1_1arg)` > & `[`arg_list`](#structmetal_1_1debug_1_1frame_1ab889d18cd842405b680da7b77e658397)`() const` | Get the already read argument list. This means it does not need to be read again.
`public inline const `[`arg`](#structmetal_1_1debug_1_1arg)` & `[`arg_list`](#structmetal_1_1debug_1_1frame_1a0af3f7743079bef6446dac6af76f297c)`(std::size_t index) const` | 
`public boost::optional< `[`address_info`](#structmetal_1_1debug_1_1address__info)` > `[`addr2line`](#structmetal_1_1debug_1_1frame_1a6fbf92bc6bdf7d400e7bf1087a1bee0e)`(std::uint64_t addr) const` | Examine the program at the given address.
`public inline std::string `[`get_cstring`](#structmetal_1_1debug_1_1frame_1acd2be45507c0d3b336cab704fc04e9b1)`(std::size_t index)` | This function returns the cstring of the argument requested, if it is a null-terminated string. This will take care of the possible ellipsis of passed cstrings.
`public std::unordered_map< std::string, std::uint64_t > `[`regs`](#structmetal_1_1debug_1_1frame_1ab97f7564845c9e1cdc76a4bcca882900)`()` | Returns the map of the registers and their values.
`public void `[`set`](#structmetal_1_1debug_1_1frame_1a29a0615d72fbd0e30a9108913b6fafa5)`(const std::string & var,const std::string & val)` | Set a variable in the current frame.
`public void `[`set`](#structmetal_1_1debug_1_1frame_1ae03fb29a3f6aaccd4908ba40830a0655)`(const std::string & var,std::size_t idx,const std::string & val)` | Set a member of an array in the current frame.
`public boost::optional< `[`var`](#structmetal_1_1debug_1_1var)` > `[`call`](#structmetal_1_1debug_1_1frame_1a75f34e66f5c9e3eb2979afe27fee0915)`(const std::string & cl)` | Call a function in the current frame. If not void the return value holds an instance of gdb::var.
`public `[`var`](#structmetal_1_1debug_1_1var)` `[`print`](#structmetal_1_1debug_1_1frame_1a07ac0bfc96b351fe94b484e3505ef08a)`(const std::string & id,bool bitwise)` | Print the value of a symbol in the current frame.
`public void `[`return_`](#structmetal_1_1debug_1_1frame_1a1b21452ba0ead825c6150184b4636956)`(const std::string & value)` | Return from the current function.
`public void `[`set_exit`](#structmetal_1_1debug_1_1frame_1a38e52d6bbc1bf3b3e72b4c5f93c3c88e)`(int code)` | Sets the program to have exited. This is necessary for embedded environments where there is no operating system.
`public void `[`select`](#structmetal_1_1debug_1_1frame_1a213faa2da29a2242e004fb2a4f170cad)`(int frame)` | This function switches the current frame. The frame of the break-point location is zero, while adding one is always the next outer frame i.e. function call.
`public std::vector< `[`backtrace_elem`](#structmetal_1_1debug_1_1backtrace__elem)` > `[`backtrace`](#structmetal_1_1debug_1_1frame_1a879dd6b7f219c9c5cbfb7af8755d592e)`()` | This function returns the backtrace of the current position.
`public std::ostream & `[`log`](#structmetal_1_1debug_1_1frame_1a27d8932327a9bff8bb9a0e9bcdf02f57)`()` | This function allows access to the log sink of the gdb-runner.
`public class interpreter & `[`interpreter`](#structmetal_1_1debug_1_1frame_1a95979aed949733f40db97b68072715bc)`()` | Gives a reference to the interpreter.
`public void `[`disable`](#structmetal_1_1debug_1_1frame_1ac7aa06f4c83635c5cc242a3411074237)`(const `[`break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` | Disable a breakpoint.
`public void `[`enable`](#structmetal_1_1debug_1_1frame_1ac285526ffefc83edbae40a6d350637e7)`(const `[`break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` | Reenable a breakpoint.
`public std::vector< std::uint8_t > `[`read_memory`](#structmetal_1_1debug_1_1frame_1a10f1047904edceee74320c8e16d22fea)`(std::uint64_t addr,std::size_t size)` | Read a chunk of memory.
`public void `[`write_memory`](#structmetal_1_1debug_1_1frame_1a5974aa2dc08dc7c702e03a6b6bfd290e)`(std::uint64_t addr,const std::vector< std::uint8_t > & vec)` | Write a chunk of memory.

## Members

#### `public inline const std::string & `[`id`](#structmetal_1_1debug_1_1frame_1a8bb2ce05fca25dc45d96e51014bccf72)`() const` 

Get the id of the current frame.

#### `public inline const std::vector< `[`arg`](#structmetal_1_1debug_1_1arg)` > & `[`arg_list`](#structmetal_1_1debug_1_1frame_1ab889d18cd842405b680da7b77e658397)`() const` 

Get the already read argument list. This means it does not need to be read again.

This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.

This function is for convenience and let's the user access elements in the argument list. 
#### Parameters
* `index` The index for the element.

#### `public inline const `[`arg`](#structmetal_1_1debug_1_1arg)` & `[`arg_list`](#structmetal_1_1debug_1_1frame_1a0af3f7743079bef6446dac6af76f297c)`(std::size_t index) const` 

#### `public boost::optional< `[`address_info`](#structmetal_1_1debug_1_1address__info)` > `[`addr2line`](#structmetal_1_1debug_1_1frame_1a6fbf92bc6bdf7d400e7bf1087a1bee0e)`(std::uint64_t addr) const` 

Examine the program at the given address.

#### Returns
Only returns a set value, if the address is in the right space.

#### `public inline std::string `[`get_cstring`](#structmetal_1_1debug_1_1frame_1acd2be45507c0d3b336cab704fc04e9b1)`(std::size_t index)` 

This function returns the cstring of the argument requested, if it is a null-terminated string. This will take care of the possible ellipsis of passed cstrings.

#### Parameters
* `index` Position of the argument the cstring shall be obtained from.

#### `public std::unordered_map< std::string, std::uint64_t > `[`regs`](#structmetal_1_1debug_1_1frame_1ab97f7564845c9e1cdc76a4bcca882900)`()` 

Returns the map of the registers and their values.

#### `public void `[`set`](#structmetal_1_1debug_1_1frame_1a29a0615d72fbd0e30a9108913b6fafa5)`(const std::string & var,const std::string & val)` 

Set a variable in the current frame.

#### `public void `[`set`](#structmetal_1_1debug_1_1frame_1ae03fb29a3f6aaccd4908ba40830a0655)`(const std::string & var,std::size_t idx,const std::string & val)` 

Set a member of an array in the current frame.

#### `public boost::optional< `[`var`](#structmetal_1_1debug_1_1var)` > `[`call`](#structmetal_1_1debug_1_1frame_1a75f34e66f5c9e3eb2979afe27fee0915)`(const std::string & cl)` 

Call a function in the current frame. If not void the return value holds an instance of gdb::var.

#### `public `[`var`](#structmetal_1_1debug_1_1var)` `[`print`](#structmetal_1_1debug_1_1frame_1a07ac0bfc96b351fe94b484e3505ef08a)`(const std::string & id,bool bitwise)` 

Print the value of a symbol in the current frame.

#### Parameters
* `id` The name of the symbol 

* `bitwise` If set true, the value will be printed as an array of binary values. 

#### Returns
The printed value

#### `public void `[`return_`](#structmetal_1_1debug_1_1frame_1a1b21452ba0ead825c6150184b4636956)`(const std::string & value)` 

Return from the current function.

#### Parameters
* `value` The return value, needs to be passed if the return is not void.

#### `public void `[`set_exit`](#structmetal_1_1debug_1_1frame_1a38e52d6bbc1bf3b3e72b4c5f93c3c88e)`(int code)` 

Sets the program to have exited. This is necessary for embedded environments where there is no operating system.

> Do only use it in an embedded environment. 

#### Parameters
* `code` The exit code.

#### `public void `[`select`](#structmetal_1_1debug_1_1frame_1a213faa2da29a2242e004fb2a4f170cad)`(int frame)` 

This function switches the current frame. The frame of the break-point location is zero, while adding one is always the next outer frame i.e. function call.

Example

```cpp
void foo()
{
}

void bar()
{
   int value = 42;
   foo();
}
```

If the breakpoint is in `foo()`, selecting frame 1, will yield the frame of bar. E.g.:

```cpp
void invoke(frame &fr)
{
   fr.select(1); //select bar
   auto val = fr.print("value");
   assert(val.value == "42");
}
```

#### Parameters
* `frame` The frame to be selected.

#### `public std::vector< `[`backtrace_elem`](#structmetal_1_1debug_1_1backtrace__elem)` > `[`backtrace`](#structmetal_1_1debug_1_1frame_1a879dd6b7f219c9c5cbfb7af8755d592e)`()` 

This function returns the backtrace of the current position.

**See also**: The the gdb [documentation](https://sourceware.org/gdb/onlinedocs/gdb/Backtrace.html) for more details.

#### Returns
A vector of the backtrace elements.

#### `public std::ostream & `[`log`](#structmetal_1_1debug_1_1frame_1a27d8932327a9bff8bb9a0e9bcdf02f57)`()` 

This function allows access to the log sink of the gdb-runner.

#### `public class interpreter & `[`interpreter`](#structmetal_1_1debug_1_1frame_1a95979aed949733f40db97b68072715bc)`()` 

Gives a reference to the interpreter.

#### `public void `[`disable`](#structmetal_1_1debug_1_1frame_1ac7aa06f4c83635c5cc242a3411074237)`(const `[`break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` 

Disable a breakpoint.

#### `public void `[`enable`](#structmetal_1_1debug_1_1frame_1ac285526ffefc83edbae40a6d350637e7)`(const `[`break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` 

Reenable a breakpoint.

#### `public std::vector< std::uint8_t > `[`read_memory`](#structmetal_1_1debug_1_1frame_1a10f1047904edceee74320c8e16d22fea)`(std::uint64_t addr,std::size_t size)` 

Read a chunk of memory.

#### `public void `[`write_memory`](#structmetal_1_1debug_1_1frame_1a5974aa2dc08dc7c702e03a6b6bfd290e)`(std::uint64_t addr,const std::vector< std::uint8_t > & vec)` 

Write a chunk of memory.

# struct `metal::debug::interpreter_error` 

```
struct metal::debug::interpreter_error
  : public runtime_error
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::debug::location` 

Simple structure representing a location in code.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`file`](#structmetal_1_1debug_1_1location_1a7d0c508fdfedf8125d9b84e9f85fbfeb) | The file the location is in.
`public int `[`line`](#structmetal_1_1debug_1_1location_1a68ecdd352574fe88204f0c9b5e91ed84) | The line in the file.

## Members

#### `public std::string `[`file`](#structmetal_1_1debug_1_1location_1a7d0c508fdfedf8125d9b84e9f85fbfeb) 

The file the location is in.

#### `public int `[`line`](#structmetal_1_1debug_1_1location_1a68ecdd352574fe88204f0c9b5e91ed84) 

The line in the file.

# struct `metal::debug::var` 

This type represents a variable in gdb, as given by [frame::print](#structmetal_1_1debug_1_1frame_1a07ac0bfc96b351fe94b484e3505ef08a) or [frame::call](#structmetal_1_1debug_1_1frame_1a75f34e66f5c9e3eb2979afe27fee0915).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::uint64_t > `[`ref`](#structmetal_1_1debug_1_1var_1abd06723807cfdf6964c686e745499a36) | 
`public std::string `[`value`](#structmetal_1_1debug_1_1var_1a4ea0dcd491a3efb2dfa6b6f0a49e3a3e) | The address of the target the value is a reference.
`public `[`cstring_t`](#structmetal_1_1debug_1_1cstring__t)` `[`cstring`](#structmetal_1_1debug_1_1var_1a35a3ca47be9accdc44418ec346f8da3f) | The value as cstring if available.

## Members

#### `public boost::optional< std::uint64_t > `[`ref`](#structmetal_1_1debug_1_1var_1abd06723807cfdf6964c686e745499a36) 

#### `public std::string `[`value`](#structmetal_1_1debug_1_1var_1a4ea0dcd491a3efb2dfa6b6f0a49e3a3e) 

The address of the target the value is a reference.

The actually value

#### `public `[`cstring_t`](#structmetal_1_1debug_1_1cstring__t)` `[`cstring`](#structmetal_1_1debug_1_1var_1a35a3ca47be9accdc44418ec346f8da3f) 

The value as cstring if available.

# namespace `metal::gdb` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`metal::gdb::process`](#classmetal_1_1gdb_1_1process) | 

# class `metal::gdb::process` 

```
class metal::gdb::process
  : public metal::debug::process
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public void `[`reset_timer`](#classmetal_1_1gdb_1_1process_1a3f99a4e61c9a6128fa0eb904f9577f3f)`()` | 
`public inline const std::map< int, `[`break_point`](#classmetal_1_1debug_1_1break__point)` * > & `[`break_point_map`](#classmetal_1_1gdb_1_1process_1abd686aac3b250fd6fe2c7944ca27f5c9)`() const` | 
`public  `[`process`](#classmetal_1_1gdb_1_1process_1a3717858546ffd8977d324e52154b08fa)`(const boost::filesystem::path & gdb,const std::string & exe,const std::vector< std::string > & args)` | 
`public  `[`~process`](#classmetal_1_1gdb_1_1process_1aa40d659f8e01bc12bfec3f46631c858e)`() = default` | 
`public void `[`run`](#classmetal_1_1gdb_1_1process_1aeefd54b5a20b53db4d77425f00a941b0)`()` | 

## Members

#### `public void `[`reset_timer`](#classmetal_1_1gdb_1_1process_1a3f99a4e61c9a6128fa0eb904f9577f3f)`()` 

#### `public inline const std::map< int, `[`break_point`](#classmetal_1_1debug_1_1break__point)` * > & `[`break_point_map`](#classmetal_1_1gdb_1_1process_1abd686aac3b250fd6fe2c7944ca27f5c9)`() const` 

#### `public  `[`process`](#classmetal_1_1gdb_1_1process_1a3717858546ffd8977d324e52154b08fa)`(const boost::filesystem::path & gdb,const std::string & exe,const std::vector< std::string > & args)` 

#### `public  `[`~process`](#classmetal_1_1gdb_1_1process_1aa40d659f8e01bc12bfec3f46631c858e)`() = default` 

#### `public void `[`run`](#classmetal_1_1gdb_1_1process_1aeefd54b5a20b53db4d77425f00a941b0)`()` 

# namespace `metal::gdb::mi2` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)            | Class indicating the result of the gdb operation.
`enum `[`print_values`](#types_8hpp_1a769b428fd7fd8822e4e806c9a10d4586)            | 
`enum `[`format_spec`](#types_8hpp_1a6715d3ce26722cdc8080156a7ac8cc15)            | 
`enum `[`output_format`](#types_8hpp_1a65225b398188331c525eb15135b468f2)            | 
`enum `[`disassemble_mode`](#types_8hpp_1abd998f949b668de5c40d0dd462a654ca)            | 
`public `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` `[`parse_var`](#frame__impl_8hpp_1a446ee6feaac572c40afba74858796f28)`(interpreter & interpreter_,const std::string & id,std::string value)`            | 
`public template<>`  <br/>`constexpr std::size_t `[`str_size`](#input_8hpp_1a716ad03a4907399a0f40f2a99aaef487)`(const  char)`            | 
`public inline std::size_t `[`str_size`](#input_8hpp_1a7c8395f8204604f4d4756f7c8be4a1d4)`(const std::string & str)`            | 
`public inline std::string `[`cli_command`](#input_8hpp_1ace645014fd53130d0640c8757c18c6bb)`(const boost::optional< int > & token,const std::string & command)`            | 
`public inline std::string `[`cstring`](#input_8hpp_1a2130f43f2f2c6ad1f56bbbf67bcd70d3)`(const std::string & str)`            | 
`public inline std::string `[`mi_command`](#input_8hpp_1ae70e09be5b3fb9768ca7ed3301f7ecc2)`(const boost::optional< int > & token,const std::string & operation,const std::vector< std::string > & options,const std::vector< std::string > & parameters)`            | 
`public inline std::string `[`to_string`](#output_8hpp_1a4b8b55d672afc83fe95d15cc4b578ed3)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` rc)`            | Convert the result_class to the corresponding string for debug purposes.
`public boost::optional< `[`stream_record`](#structmetal_1_1gdb_1_1mi2_1_1stream__record)` > `[`parse_stream_output`](#output_8hpp_1aac25c32581e44ccf6bf7f4f89f476e77)`(const std::string & data)`            | Try to parse a string as stream_output.
`public boost::optional< `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` > `[`parse_async_output`](#output_8hpp_1ac0524b19116fc8feff8c5707529b2afa)`(std::uint64_t token,const std::string & value)`            | Try to parse the string as asynchronous output, expecting the passed token.
`public boost::optional< std::pair< boost::optional< std::uint64_t >, `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` > > `[`parse_async_output`](#output_8hpp_1afeb0ed9579328d59adf3cc221146e2ce)`(const std::string & value)`            | Try to parse the string as asynchronous output, with the token being optional.
`public bool `[`is_gdb_end`](#output_8hpp_1ac0ec2f94589fdc7b56eaf4f8eecef4e1)`(const std::string & data)`            | Parse the end token of an output seqeuence.
`public boost::optional< `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` > `[`parse_record`](#output_8hpp_1a480096c9ce52496142dbf0b91a000957)`(std::uint64_t token,const std::string & data)`            | Parse a string as record, expecting the passed token.
`public boost::optional< std::pair< boost::optional< std::uint64_t >, `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` > > `[`parse_record`](#output_8hpp_1a5fd1e05695dae8fffd213c1e2cdf16b9)`(const std::string & data)`            | Parse a string as record, while the token is optional.
`public std::string `[`to_string`](#output_8hpp_1af99484f2353475d4abf9be4da8af14f9)`(const `[`stream_record`](#structmetal_1_1gdb_1_1mi2_1_1stream__record)` & ar)`            | 
`public std::string `[`to_string`](#output_8hpp_1af16a304cbc438699ee3a46a7520c57f6)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & res)`            | 
`public std::string `[`to_string`](#output_8hpp_1aff4266014e432a2cbe60585ff9820ebd)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & tup)`            | 
`public std::string `[`to_string`](#output_8hpp_1a7b2f1cbc1d0c3aeca9d40e7e567c8577)`(const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & val)`            | 
`public std::string `[`to_string`](#output_8hpp_1ad1c304244146a5e96c62132fd926289a)`(const `[`list`](#structmetal_1_1gdb_1_1mi2_1_1list)` & ls)`            | 
`public std::string `[`to_string`](#output_8hpp_1aa3f1d37e9fdeb6b60b3974516baa99eb)`(const `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` & ao)`            | 
`public std::string `[`to_string`](#output_8hpp_1a15366f4654039f8c92a6bc975f873c77)`(const `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` & ro)`            | 
`public const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`find`](#types_8hpp_1a91e6bf9f663e16cd7d429d84054c6500)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & input,const char * id)`            | 
`public boost::optional< const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & > `[`find_if`](#types_8hpp_1a87783f76879faab015929428da95404a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & input,const char * id)`            | 
`public template<>`  <br/>`T `[`parse_result`](#types_8hpp_1a8a5e4526be4c7793b046a53b336e28ce)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > &)`            | 
`public inline char `[`to_char`](#types_8hpp_1a91825547725bdc5b1fda1cdc1943d16d)`(output_format of)`            | 
`public inline static std::string `[`quote_if`](#interpreter_8cpp_1aad7c5fe87565a84051b96e5b9fd70bc3)`(const std::string & str)`            | 
`public template<>`  <br/>`constexpr bool `[`needs_record`](#interpreter_8cpp_1a5a8e0f2abf7dda0acd36abfd13368de6)`()`            | 
`public static std::string `[`loc_for_break`](#interpreter_8cpp_1afd024af4b34cec809cfecc2fe12447f0)`(const linespec_location & exp)`            | 
`public static std::string `[`loc_for_break`](#interpreter_8cpp_1a4f2bac9adb056d0568e8d243d8670a5b)`(const explicit_location & exp)`            | 
`public static std::string `[`loc_for_break`](#interpreter_8cpp_1aa52e7722f8744aa1c2468577166ea3bd)`(const address_location & exp)`            | 
`public static std::string `[`loc_str`](#interpreter_8cpp_1ac273a7ddc23a04ce4f9341f3f0ed86cf)`(const linespec_location & exp)`            | 
`public static std::string `[`loc_str`](#interpreter_8cpp_1a931996f54ea9e683615d068d9abb6fae)`(const explicit_location & exp)`            | 
`public static std::string `[`loc_str`](#interpreter_8cpp_1add4b5325ffc9ff0e5c2c0b1a15f7d97d)`(const address_location & exp)`            | 
`public inline unsigned long long `[`my_stoull`](#types_8cpp_1ac4fbf87600839e63bc27d21e79dce16f)`(const std::string & str,std::size_t * pos,int base)`            | 
`public template<>`  <br/>`inline constexpr auto `[`reflect`](#types_8cpp_1abbef8925ea246e3456a95f56b375ce7e)`(const T &)`            | 
`public template<>`  <br/>`error_ `[`parse_result`](#types_8cpp_1af27401aea46e048118a33eab27322343)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`breakpoint `[`parse_result`](#types_8cpp_1a91eaa26ee601e50ee2ede61c9434b6cc)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`watchpoint `[`parse_result`](#types_8cpp_1aab8236257113dab426d4e7baabc56faf)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`arg `[`parse_result`](#types_8cpp_1a696cb1efab203c011991524d11b16c3b)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`frame `[`parse_result`](#types_8cpp_1abc9aa7b13b02d9f2a6fa3ffc1fae5d91)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread `[`parse_result`](#types_8cpp_1a973eb2b2ce14c6c40e437eea708c6d0e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`groups `[`parse_result`](#types_8cpp_1a73ef8463fa5e4a8b2265381c5627d86a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_info `[`parse_result`](#types_8cpp_1ab081483fe9eda3c786dc09d40ddae03e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_state `[`parse_result`](#types_8cpp_1a618583dc4db94e0abad822b855afe317)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & ts)`            | 
`public template<>`  <br/>`thread_id_list `[`parse_result`](#types_8cpp_1aa9ffe944d9d5c70b7eb791197196b6d2)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & ts)`            | 
`public template<>`  <br/>`thread_select `[`parse_result`](#types_8cpp_1a3cc9470972ec4f46300a05f23126cd66)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`ada_task_info `[`parse_result`](#types_8cpp_1ae3e0aa3a5632bc4c7dfe5bbcb1f4ada5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`varobj `[`parse_result`](#types_8cpp_1a9bd1c87afa8fe794c41e498fdbd56b74)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`varobj_update `[`parse_result`](#types_8cpp_1a8e85bc52f56f937b51b396ad005f319d)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`line_asm_insn `[`parse_result`](#types_8cpp_1a5ba195de0bce503c4a9c1fb7c0bd2aca)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`src_and_asm_line `[`parse_result`](#types_8cpp_1a038404395af2cf777d02de6473d4162c)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`register_value `[`parse_result`](#types_8cpp_1a7a19935a85a2a20ceb3a3ae15e29be25)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`memory_entry `[`parse_result`](#types_8cpp_1a6203e3155e01600207b40df0ddea34fa)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`read_memory `[`parse_result`](#types_8cpp_1aa455b3d886b49b7d4adea712d2955749)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`read_memory_bytes `[`parse_result`](#types_8cpp_1a59827b86a4097a78e0de8e68c4a738c8)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`boost::optional< found_tracepoint > `[`parse_result`](#types_8cpp_1ae17ff1b0469910233968075930ea4c88)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`memory_region `[`parse_result`](#types_8cpp_1adfba1ad96c0357deea21f7babc2dc33d)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`traceframe_collection `[`parse_result`](#types_8cpp_1aad6c34d355014575f10b0e6fa7c0cceb)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`trace_variable `[`parse_result`](#types_8cpp_1a9f87ce892ddaeb1fb96f7c2f986cc023)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`trace_status `[`parse_result`](#types_8cpp_1a8c54fd381e64fe62706e6090c1e857ac)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`symbol_line `[`parse_result`](#types_8cpp_1ac07a96d43cc36c7215e705c1daeb34a3)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`source_info `[`parse_result`](#types_8cpp_1ab5dd3ca16946f9d001897bc2b7d73575)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`download_info `[`parse_result`](#types_8cpp_1a9e62ddbb9b1bb2db6db06761ae27250a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`download_status `[`parse_result`](#types_8cpp_1a5b1191dd8a21058eb45260f6a8fc34a5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`connection_notification `[`parse_result`](#types_8cpp_1ac81621de1a2d4b3c1c6e3eaea95e2623)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`info_ada_exception `[`parse_result`](#types_8cpp_1afd9251dffee93f04b547532760c69c10)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_group_added `[`parse_result`](#types_8cpp_1ae8ce68866a169a2151beec2e3f375e29)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_group_removed `[`parse_result`](#types_8cpp_1a60cb2a2fed2a4985ae05465b3c5bc10e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_group_started `[`parse_result`](#types_8cpp_1a4cab64d224c5d5aec7937abb294c6890)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_group_exited `[`parse_result`](#types_8cpp_1af17885bd0cd55c9655b4053f5a59ec65)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_created `[`parse_result`](#types_8cpp_1ad07e7d6043217f6c972f6104ebf1b835)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_exited `[`parse_result`](#types_8cpp_1a8c4107e6a5482ea93512b76b6167aab5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`thread_selected `[`parse_result`](#types_8cpp_1ad12c9ca5a3975f3895d651dccb258290)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`library_loaded `[`parse_result`](#types_8cpp_1a7963a35a8d2a98dda6b746455999449c)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`traceframe_changed `[`parse_result`](#types_8cpp_1af333e9e0c1d8d0e4e166d86dc83722a4)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`tsv_frame `[`parse_result`](#types_8cpp_1ad665c929d337b4c32eee5434b197f7a3)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`tsv_modified `[`parse_result`](#types_8cpp_1a1cd12f1983110d293f42735fcf8d52a0)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`breakpoint_created `[`parse_result`](#types_8cpp_1a9b1ee115c95138facdfddcfba75d6ad7)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`breakpoint_modified `[`parse_result`](#types_8cpp_1aea981a82dfce448c6b345d3dc75c81a7)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`breakpoint_deleted `[`parse_result`](#types_8cpp_1a3d3365c90aa0bf88941cb3bb58449566)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`record_started `[`parse_result`](#types_8cpp_1acc6c9156de2c83e2854c78a5b31edc46)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`record_stopped `[`parse_result`](#types_8cpp_1ad3c8803e251736b3e05529e725376a40)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`cmd_param_changed `[`parse_result`](#types_8cpp_1a0bcf209ffa8b71cac6b504917719ecc5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`public template<>`  <br/>`memory_changed `[`parse_result`](#types_8cpp_1ac1e52bb3072dd349f3bbb97778b0babf)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)`            | 
`class `[`metal::gdb::mi2::async_record_handler_t`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t) | 
`class `[`metal::gdb::mi2::interpreter`](#classmetal_1_1gdb_1_1mi2_1_1interpreter) | 
`class `[`metal::gdb::mi2::session`](#classmetal_1_1gdb_1_1mi2_1_1session) | 
`struct `[`metal::gdb::mi2::ada_task_info`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info) | 
`struct `[`metal::gdb::mi2::address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location) | 
`struct `[`metal::gdb::mi2::arg`](#structmetal_1_1gdb_1_1mi2_1_1arg) | 
`struct `[`metal::gdb::mi2::async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output) | Class representing asynchronous output.
`struct `[`metal::gdb::mi2::async_result`](#structmetal_1_1gdb_1_1mi2_1_1async__result) | 
`struct `[`metal::gdb::mi2::breakpoint`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint) | 
`struct `[`metal::gdb::mi2::breakpoint_created`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__created) | 
`struct `[`metal::gdb::mi2::breakpoint_deleted`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__deleted) | 
`struct `[`metal::gdb::mi2::breakpoint_modified`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__modified) | 
`struct `[`metal::gdb::mi2::cmd_param_changed`](#structmetal_1_1gdb_1_1mi2_1_1cmd__param__changed) | 
`struct `[`metal::gdb::mi2::connection_notification`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification) | 
`struct `[`metal::gdb::mi2::download_info`](#structmetal_1_1gdb_1_1mi2_1_1download__info) | 
`struct `[`metal::gdb::mi2::download_status`](#structmetal_1_1gdb_1_1mi2_1_1download__status) | 
`struct `[`metal::gdb::mi2::error_`](#structmetal_1_1gdb_1_1mi2_1_1error__) | 
`struct `[`metal::gdb::mi2::exception`](#structmetal_1_1gdb_1_1mi2_1_1exception) | 
`struct `[`metal::gdb::mi2::explicit_location`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location) | 
`struct `[`metal::gdb::mi2::found_tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint) | 
`struct `[`metal::gdb::mi2::frame`](#structmetal_1_1gdb_1_1mi2_1_1frame) | 
`struct `[`metal::gdb::mi2::frame_impl`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl) | 
`struct `[`metal::gdb::mi2::groups`](#structmetal_1_1gdb_1_1mi2_1_1groups) | 
`struct `[`metal::gdb::mi2::info_ada_exception`](#structmetal_1_1gdb_1_1mi2_1_1info__ada__exception) | 
`struct `[`metal::gdb::mi2::interpreter_error`](#structmetal_1_1gdb_1_1mi2_1_1interpreter__error) | Exception for an error occuring in the gdb interpreter.
`struct `[`metal::gdb::mi2::is_vector`](#structmetal_1_1gdb_1_1mi2_1_1is__vector) | 
`struct `[`metal::gdb::mi2::is_vector< std::vector< T > >`](#structmetal_1_1gdb_1_1mi2_1_1is__vector_3_01std_1_1vector_3_01_t_01_4_01_4) | 
`struct `[`metal::gdb::mi2::library_loaded`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded) | 
`struct `[`metal::gdb::mi2::library_unloaded`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded) | 
`struct `[`metal::gdb::mi2::line_asm_insn`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn) | 
`struct `[`metal::gdb::mi2::linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location) | 
`struct `[`metal::gdb::mi2::list`](#structmetal_1_1gdb_1_1mi2_1_1list) | A list, i.e. a sequence of values or results.
`struct `[`metal::gdb::mi2::list_t`](#structmetal_1_1gdb_1_1mi2_1_1list__t) | 
`struct `[`metal::gdb::mi2::memory_changed`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed) | 
`struct `[`metal::gdb::mi2::memory_entry`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry) | 
`struct `[`metal::gdb::mi2::memory_region`](#structmetal_1_1gdb_1_1mi2_1_1memory__region) | 
`struct `[`metal::gdb::mi2::mismatched_token`](#structmetal_1_1gdb_1_1mi2_1_1mismatched__token) | Thrown if a synchronous operation has another token then expected.
`struct `[`metal::gdb::mi2::missing_value`](#structmetal_1_1gdb_1_1mi2_1_1missing__value) | 
`struct `[`metal::gdb::mi2::os_info`](#structmetal_1_1gdb_1_1mi2_1_1os__info) | 
`struct `[`metal::gdb::mi2::parser_error`](#structmetal_1_1gdb_1_1mi2_1_1parser__error) | 
`struct `[`metal::gdb::mi2::read_memory`](#structmetal_1_1gdb_1_1mi2_1_1read__memory) | 
`struct `[`metal::gdb::mi2::read_memory_bytes`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes) | 
`struct `[`metal::gdb::mi2::record_started`](#structmetal_1_1gdb_1_1mi2_1_1record__started) | 
`struct `[`metal::gdb::mi2::record_stopped`](#structmetal_1_1gdb_1_1mi2_1_1record__stopped) | 
`struct `[`metal::gdb::mi2::register_value`](#structmetal_1_1gdb_1_1mi2_1_1register__value) | 
`struct `[`metal::gdb::mi2::result`](#structmetal_1_1gdb_1_1mi2_1_1result) | A value with a key.
`struct `[`metal::gdb::mi2::result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output) | The output of a synchronous operation.
`struct `[`metal::gdb::mi2::running`](#structmetal_1_1gdb_1_1mi2_1_1running) | 
`struct `[`metal::gdb::mi2::source_info`](#structmetal_1_1gdb_1_1mi2_1_1source__info) | 
`struct `[`metal::gdb::mi2::src_and_asm_line`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line) | 
`struct `[`metal::gdb::mi2::stopped`](#structmetal_1_1gdb_1_1mi2_1_1stopped) | 
`struct `[`metal::gdb::mi2::stream_record`](#structmetal_1_1gdb_1_1mi2_1_1stream__record) | A stream record as given used by the mi2 interface.
`struct `[`metal::gdb::mi2::symbol_line`](#structmetal_1_1gdb_1_1mi2_1_1symbol__line) | 
`struct `[`metal::gdb::mi2::tag`](#structmetal_1_1gdb_1_1mi2_1_1tag) | 
`struct `[`metal::gdb::mi2::thread`](#structmetal_1_1gdb_1_1mi2_1_1thread) | 
`struct `[`metal::gdb::mi2::thread_created`](#structmetal_1_1gdb_1_1mi2_1_1thread__created) | 
`struct `[`metal::gdb::mi2::thread_exited`](#structmetal_1_1gdb_1_1mi2_1_1thread__exited) | 
`struct `[`metal::gdb::mi2::thread_group_added`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__added) | 
`struct `[`metal::gdb::mi2::thread_group_exited`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__exited) | 
`struct `[`metal::gdb::mi2::thread_group_removed`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__removed) | 
`struct `[`metal::gdb::mi2::thread_group_started`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__started) | 
`struct `[`metal::gdb::mi2::thread_id_list`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list) | 
`struct `[`metal::gdb::mi2::thread_info`](#structmetal_1_1gdb_1_1mi2_1_1thread__info) | 
`struct `[`metal::gdb::mi2::thread_select`](#structmetal_1_1gdb_1_1mi2_1_1thread__select) | 
`struct `[`metal::gdb::mi2::thread_selected`](#structmetal_1_1gdb_1_1mi2_1_1thread__selected) | 
`struct `[`metal::gdb::mi2::thread_state`](#structmetal_1_1gdb_1_1mi2_1_1thread__state) | 
`struct `[`metal::gdb::mi2::trace_status`](#structmetal_1_1gdb_1_1mi2_1_1trace__status) | 
`struct `[`metal::gdb::mi2::trace_variable`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable) | 
`struct `[`metal::gdb::mi2::traceframe_changed`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed) | 
`struct `[`metal::gdb::mi2::traceframe_changed_end`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__end) | 
`struct `[`metal::gdb::mi2::traceframe_changed_t`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__t) | 
`struct `[`metal::gdb::mi2::traceframe_collection`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection) | 
`struct `[`metal::gdb::mi2::tsv_frame`](#structmetal_1_1gdb_1_1mi2_1_1tsv__frame) | 
`struct `[`metal::gdb::mi2::tsv_modified`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified) | 
`struct `[`metal::gdb::mi2::tuple`](#structmetal_1_1gdb_1_1mi2_1_1tuple) | A tuple, i.e. a sequence of results.
`struct `[`metal::gdb::mi2::unexpected_async_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__async__record) | Thrown if a async record with token that was not expected is yielded.
`struct `[`metal::gdb::mi2::unexpected_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__record) | Is thrown if the record the interpreter yields is another than expected.
`struct `[`metal::gdb::mi2::unexpected_result_class`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class) | Thrown if the wrong result class is yielded by the operation.
`struct `[`metal::gdb::mi2::unexpected_type`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) | Thrown if the interpreter attempts to interpret the value as another type than given.
`struct `[`metal::gdb::mi2::value`](#structmetal_1_1gdb_1_1mi2_1_1value) | A value, i.e. either a string, a tuple or a list.
`struct `[`metal::gdb::mi2::varobj`](#structmetal_1_1gdb_1_1mi2_1_1varobj) | 
`struct `[`metal::gdb::mi2::varobj_update`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update) | 
`struct `[`metal::gdb::mi2::watchpoint`](#structmetal_1_1gdb_1_1mi2_1_1watchpoint) | 

## Members

#### `enum `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
done            | 
running            | 
connected            | 
error            | 
exit            | 

Class indicating the result of the gdb operation.

#### `enum `[`print_values`](#types_8hpp_1a769b428fd7fd8822e4e806c9a10d4586) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
no_values            | 
all_values            | 
simple_values            | 

#### `enum `[`format_spec`](#types_8hpp_1a6715d3ce26722cdc8080156a7ac8cc15) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
binary            | 
decimal            | 
hexadecimal            | 
octal            | 
natural            | 
zero_hexadecimal            | 
raw            | 

#### `enum `[`output_format`](#types_8hpp_1a65225b398188331c525eb15135b468f2) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
hexadecimal            | 
signed_            | 
unsigned_            | 
octal            | 
bianry            | 
address            | 
character            | 
floating            | 
string            | 
padded_hex            | 
raw            | 

#### `enum `[`disassemble_mode`](#types_8hpp_1abd998f949b668de5c40d0dd462a654ca) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
disassembly_only            | 
mixed_source_and_disassembly_deprecated            | 
disassembly_with_raw_opcodes            | 
mixed_source_and_disassembly_with_raw_opcodes_deprecated            | 
mixed_source_and_disassembly            | 
mixed_source_and_disassembly_with_raw_opcodes            | 

#### `public `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` `[`parse_var`](#frame__impl_8hpp_1a446ee6feaac572c40afba74858796f28)`(interpreter & interpreter_,const std::string & id,std::string value)` 

#### `public template<>`  <br/>`constexpr std::size_t `[`str_size`](#input_8hpp_1a716ad03a4907399a0f40f2a99aaef487)`(const  char)` 

#### `public inline std::size_t `[`str_size`](#input_8hpp_1a7c8395f8204604f4d4756f7c8be4a1d4)`(const std::string & str)` 

#### `public inline std::string `[`cli_command`](#input_8hpp_1ace645014fd53130d0640c8757c18c6bb)`(const boost::optional< int > & token,const std::string & command)` 

#### `public inline std::string `[`cstring`](#input_8hpp_1a2130f43f2f2c6ad1f56bbbf67bcd70d3)`(const std::string & str)` 

#### `public inline std::string `[`mi_command`](#input_8hpp_1ae70e09be5b3fb9768ca7ed3301f7ecc2)`(const boost::optional< int > & token,const std::string & operation,const std::vector< std::string > & options,const std::vector< std::string > & parameters)` 

#### `public inline std::string `[`to_string`](#output_8hpp_1a4b8b55d672afc83fe95d15cc4b578ed3)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` rc)` 

Convert the result_class to the corresponding string for debug purposes.

#### `public boost::optional< `[`stream_record`](#structmetal_1_1gdb_1_1mi2_1_1stream__record)` > `[`parse_stream_output`](#output_8hpp_1aac25c32581e44ccf6bf7f4f89f476e77)`(const std::string & data)` 

Try to parse a string as stream_output.

Try to parste the string as stream output.

#### `public boost::optional< `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` > `[`parse_async_output`](#output_8hpp_1ac0524b19116fc8feff8c5707529b2afa)`(std::uint64_t token,const std::string & value)` 

Try to parse the string as asynchronous output, expecting the passed token.

#### `public boost::optional< std::pair< boost::optional< std::uint64_t >, `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` > > `[`parse_async_output`](#output_8hpp_1afeb0ed9579328d59adf3cc221146e2ce)`(const std::string & value)` 

Try to parse the string as asynchronous output, with the token being optional.

#### `public bool `[`is_gdb_end`](#output_8hpp_1ac0ec2f94589fdc7b56eaf4f8eecef4e1)`(const std::string & data)` 

Parse the end token of an output seqeuence.

#### `public boost::optional< `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` > `[`parse_record`](#output_8hpp_1a480096c9ce52496142dbf0b91a000957)`(std::uint64_t token,const std::string & data)` 

Parse a string as record, expecting the passed token.

#### `public boost::optional< std::pair< boost::optional< std::uint64_t >, `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` > > `[`parse_record`](#output_8hpp_1a5fd1e05695dae8fffd213c1e2cdf16b9)`(const std::string & data)` 

Parse a string as record, while the token is optional.

#### `public std::string `[`to_string`](#output_8hpp_1af99484f2353475d4abf9be4da8af14f9)`(const `[`stream_record`](#structmetal_1_1gdb_1_1mi2_1_1stream__record)` & ar)` 

#### `public std::string `[`to_string`](#output_8hpp_1af16a304cbc438699ee3a46a7520c57f6)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & res)` 

#### `public std::string `[`to_string`](#output_8hpp_1aff4266014e432a2cbe60585ff9820ebd)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & tup)` 

#### `public std::string `[`to_string`](#output_8hpp_1a7b2f1cbc1d0c3aeca9d40e7e567c8577)`(const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & val)` 

#### `public std::string `[`to_string`](#output_8hpp_1ad1c304244146a5e96c62132fd926289a)`(const `[`list`](#structmetal_1_1gdb_1_1mi2_1_1list)` & ls)` 

#### `public std::string `[`to_string`](#output_8hpp_1aa3f1d37e9fdeb6b60b3974516baa99eb)`(const `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output)` & ao)` 

#### `public std::string `[`to_string`](#output_8hpp_1a15366f4654039f8c92a6bc975f873c77)`(const `[`result_output`](#structmetal_1_1gdb_1_1mi2_1_1result__output)` & ro)` 

#### `public const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`find`](#types_8hpp_1a91e6bf9f663e16cd7d429d84054c6500)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & input,const char * id)` 

#### `public boost::optional< const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & > `[`find_if`](#types_8hpp_1a87783f76879faab015929428da95404a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & input,const char * id)` 

#### `public template<>`  <br/>`T `[`parse_result`](#types_8hpp_1a8a5e4526be4c7793b046a53b336e28ce)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > &)` 

#### `public inline char `[`to_char`](#types_8hpp_1a91825547725bdc5b1fda1cdc1943d16d)`(output_format of)` 

#### `public inline static std::string `[`quote_if`](#interpreter_8cpp_1aad7c5fe87565a84051b96e5b9fd70bc3)`(const std::string & str)` 

#### `public template<>`  <br/>`constexpr bool `[`needs_record`](#interpreter_8cpp_1a5a8e0f2abf7dda0acd36abfd13368de6)`()` 

#### `public static std::string `[`loc_for_break`](#interpreter_8cpp_1afd024af4b34cec809cfecc2fe12447f0)`(const linespec_location & exp)` 

#### `public static std::string `[`loc_for_break`](#interpreter_8cpp_1a4f2bac9adb056d0568e8d243d8670a5b)`(const explicit_location & exp)` 

#### `public static std::string `[`loc_for_break`](#interpreter_8cpp_1aa52e7722f8744aa1c2468577166ea3bd)`(const address_location & exp)` 

#### `public static std::string `[`loc_str`](#interpreter_8cpp_1ac273a7ddc23a04ce4f9341f3f0ed86cf)`(const linespec_location & exp)` 

#### `public static std::string `[`loc_str`](#interpreter_8cpp_1a931996f54ea9e683615d068d9abb6fae)`(const explicit_location & exp)` 

#### `public static std::string `[`loc_str`](#interpreter_8cpp_1add4b5325ffc9ff0e5c2c0b1a15f7d97d)`(const address_location & exp)` 

#### `public inline unsigned long long `[`my_stoull`](#types_8cpp_1ac4fbf87600839e63bc27d21e79dce16f)`(const std::string & str,std::size_t * pos,int base)` 

#### `public template<>`  <br/>`inline constexpr auto `[`reflect`](#types_8cpp_1abbef8925ea246e3456a95f56b375ce7e)`(const T &)` 

#### `public template<>`  <br/>`error_ `[`parse_result`](#types_8cpp_1af27401aea46e048118a33eab27322343)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`breakpoint `[`parse_result`](#types_8cpp_1a91eaa26ee601e50ee2ede61c9434b6cc)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`watchpoint `[`parse_result`](#types_8cpp_1aab8236257113dab426d4e7baabc56faf)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`arg `[`parse_result`](#types_8cpp_1a696cb1efab203c011991524d11b16c3b)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`frame `[`parse_result`](#types_8cpp_1abc9aa7b13b02d9f2a6fa3ffc1fae5d91)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread `[`parse_result`](#types_8cpp_1a973eb2b2ce14c6c40e437eea708c6d0e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`groups `[`parse_result`](#types_8cpp_1a73ef8463fa5e4a8b2265381c5627d86a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_info `[`parse_result`](#types_8cpp_1ab081483fe9eda3c786dc09d40ddae03e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_state `[`parse_result`](#types_8cpp_1a618583dc4db94e0abad822b855afe317)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & ts)` 

#### `public template<>`  <br/>`thread_id_list `[`parse_result`](#types_8cpp_1aa9ffe944d9d5c70b7eb791197196b6d2)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & ts)` 

#### `public template<>`  <br/>`thread_select `[`parse_result`](#types_8cpp_1a3cc9470972ec4f46300a05f23126cd66)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`ada_task_info `[`parse_result`](#types_8cpp_1ae3e0aa3a5632bc4c7dfe5bbcb1f4ada5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`varobj `[`parse_result`](#types_8cpp_1a9bd1c87afa8fe794c41e498fdbd56b74)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`varobj_update `[`parse_result`](#types_8cpp_1a8e85bc52f56f937b51b396ad005f319d)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`line_asm_insn `[`parse_result`](#types_8cpp_1a5ba195de0bce503c4a9c1fb7c0bd2aca)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`src_and_asm_line `[`parse_result`](#types_8cpp_1a038404395af2cf777d02de6473d4162c)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`register_value `[`parse_result`](#types_8cpp_1a7a19935a85a2a20ceb3a3ae15e29be25)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`memory_entry `[`parse_result`](#types_8cpp_1a6203e3155e01600207b40df0ddea34fa)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`read_memory `[`parse_result`](#types_8cpp_1aa455b3d886b49b7d4adea712d2955749)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`read_memory_bytes `[`parse_result`](#types_8cpp_1a59827b86a4097a78e0de8e68c4a738c8)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`boost::optional< found_tracepoint > `[`parse_result`](#types_8cpp_1ae17ff1b0469910233968075930ea4c88)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`memory_region `[`parse_result`](#types_8cpp_1adfba1ad96c0357deea21f7babc2dc33d)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`traceframe_collection `[`parse_result`](#types_8cpp_1aad6c34d355014575f10b0e6fa7c0cceb)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`trace_variable `[`parse_result`](#types_8cpp_1a9f87ce892ddaeb1fb96f7c2f986cc023)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`trace_status `[`parse_result`](#types_8cpp_1a8c54fd381e64fe62706e6090c1e857ac)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`symbol_line `[`parse_result`](#types_8cpp_1ac07a96d43cc36c7215e705c1daeb34a3)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`source_info `[`parse_result`](#types_8cpp_1ab5dd3ca16946f9d001897bc2b7d73575)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`download_info `[`parse_result`](#types_8cpp_1a9e62ddbb9b1bb2db6db06761ae27250a)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`download_status `[`parse_result`](#types_8cpp_1a5b1191dd8a21058eb45260f6a8fc34a5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`connection_notification `[`parse_result`](#types_8cpp_1ac81621de1a2d4b3c1c6e3eaea95e2623)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`info_ada_exception `[`parse_result`](#types_8cpp_1afd9251dffee93f04b547532760c69c10)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_group_added `[`parse_result`](#types_8cpp_1ae8ce68866a169a2151beec2e3f375e29)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_group_removed `[`parse_result`](#types_8cpp_1a60cb2a2fed2a4985ae05465b3c5bc10e)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_group_started `[`parse_result`](#types_8cpp_1a4cab64d224c5d5aec7937abb294c6890)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_group_exited `[`parse_result`](#types_8cpp_1af17885bd0cd55c9655b4053f5a59ec65)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_created `[`parse_result`](#types_8cpp_1ad07e7d6043217f6c972f6104ebf1b835)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_exited `[`parse_result`](#types_8cpp_1a8c4107e6a5482ea93512b76b6167aab5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`thread_selected `[`parse_result`](#types_8cpp_1ad12c9ca5a3975f3895d651dccb258290)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`library_loaded `[`parse_result`](#types_8cpp_1a7963a35a8d2a98dda6b746455999449c)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`traceframe_changed `[`parse_result`](#types_8cpp_1af333e9e0c1d8d0e4e166d86dc83722a4)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`tsv_frame `[`parse_result`](#types_8cpp_1ad665c929d337b4c32eee5434b197f7a3)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`tsv_modified `[`parse_result`](#types_8cpp_1a1cd12f1983110d293f42735fcf8d52a0)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`breakpoint_created `[`parse_result`](#types_8cpp_1a9b1ee115c95138facdfddcfba75d6ad7)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`breakpoint_modified `[`parse_result`](#types_8cpp_1aea981a82dfce448c6b345d3dc75c81a7)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`breakpoint_deleted `[`parse_result`](#types_8cpp_1a3d3365c90aa0bf88941cb3bb58449566)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`record_started `[`parse_result`](#types_8cpp_1acc6c9156de2c83e2854c78a5b31edc46)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`record_stopped `[`parse_result`](#types_8cpp_1ad3c8803e251736b3e05529e725376a40)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`cmd_param_changed `[`parse_result`](#types_8cpp_1a0bcf209ffa8b71cac6b504917719ecc5)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

#### `public template<>`  <br/>`memory_changed `[`parse_result`](#types_8cpp_1ac1e52bb3072dd349f3bbb97778b0babf)`(const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & r)` 

# class `metal::gdb::mi2::async_record_handler_t` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`async_record_handler_t`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ad6ee224d706cec33c072821096f1b3ed)`(boost::signals2::signal< void(const `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output) &)`> & async_sink)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_added`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a6067cf46b2bfae07ed67fa1ec7fd8abf)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_removed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a6344353cd675fc49ec3fed26e93b234c)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_started`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1af066787eadbe24bcb3d9c575edb58758)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_exited`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a04c3f66d1f9c35ef91b5c692c6cb9ba5)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ab34f14c1555642c199e8cde9d65acae7)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_exited`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a352c24c25190358dd838a3c3b158148f)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_selected`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a04c102d364cd681660df9f98e0deb8cc)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_library_loaded`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ada8b1aeb0157fbb9929766db130c5ffd)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_library_unloaded`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a89ff8467adbe275c2aa312bae1c299bc)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_traceframe_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a677f1cd9be4a941fb0877e0833899e7c)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_traceframe_changed_end`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a4011c9e154a14849c9de003732cf59c2)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a50d0f118ea039c8eae4ba9da7b488a71)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_deleted`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a5c2c6d1018a6efd7f15b60f1c1d154c1)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_modified`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a9d9300fd166adbb5a358c1eb2cb4a11a)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1aedac0abf0b18c088e746c1676b109605)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_modified`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1af9cb4a8bdd334d59485e1b81861d1147)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_deleted`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a8d862f3250e06cd375cda8b13c3375db)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_record_started`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a3e02205fba924e908a3ac8cfbaf99960)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_record_stopped`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a45f93861342274d4cf2eb0c8f1114c5b)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_cmd_param_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ab4020b319728a437ff6b81a8239122a9)`(Args &&... args)` | 
`public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_memory_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1afdb35f69ff916564e227c9ff608e5527)`(Args &&... args)` | 

## Members

#### `public inline  `[`async_record_handler_t`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ad6ee224d706cec33c072821096f1b3ed)`(boost::signals2::signal< void(const `[`async_output`](#structmetal_1_1gdb_1_1mi2_1_1async__output) &)`> & async_sink)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_added`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a6067cf46b2bfae07ed67fa1ec7fd8abf)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_removed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a6344353cd675fc49ec3fed26e93b234c)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_started`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1af066787eadbe24bcb3d9c575edb58758)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_group_exited`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a04c3f66d1f9c35ef91b5c692c6cb9ba5)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ab34f14c1555642c199e8cde9d65acae7)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_exited`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a352c24c25190358dd838a3c3b158148f)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_thread_selected`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a04c102d364cd681660df9f98e0deb8cc)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_library_loaded`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ada8b1aeb0157fbb9929766db130c5ffd)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_library_unloaded`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a89ff8467adbe275c2aa312bae1c299bc)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_traceframe_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a677f1cd9be4a941fb0877e0833899e7c)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_traceframe_changed_end`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a4011c9e154a14849c9de003732cf59c2)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a50d0f118ea039c8eae4ba9da7b488a71)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_deleted`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a5c2c6d1018a6efd7f15b60f1c1d154c1)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_tsv_modified`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a9d9300fd166adbb5a358c1eb2cb4a11a)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_created`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1aedac0abf0b18c088e746c1676b109605)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_modified`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1af9cb4a8bdd334d59485e1b81861d1147)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_breakpoint_deleted`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a8d862f3250e06cd375cda8b13c3375db)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_record_started`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a3e02205fba924e908a3ac8cfbaf99960)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_record_stopped`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1a45f93861342274d4cf2eb0c8f1114c5b)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_cmd_param_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1ab4020b319728a437ff6b81a8239122a9)`(Args &&... args)` 

#### `public template<>`  <br/>`inline boost::signals2::scoped_connection `[`connect_memory_changed`](#classmetal_1_1gdb_1_1mi2_1_1async__record__handler__t_1afdb35f69ff916564e227c9ff608e5527)`(Args &&... args)` 

# class `metal::gdb::mi2::interpreter` 

```
class metal::gdb::mi2::interpreter
  : public metal::debug::interpreter_impl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public async_record_handler_t `[`async_record_handler`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac6bb7407d2e855a895bd49f078075d2e) | 
`public  `[`interpreter`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e6bdfd47eded38581141d82665271ee)`(boost::process::async_pipe & out,boost::process::async_pipe & in,boost::asio::yield_context & yield_,std::ostream & fwd)` | 
`public inline boost::signals2::signal< void(const std::string &)> & `[`stream_console_sig`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4b0dd9d12ce1b82db9b7f0cef87d945f)`()` | 
`public inline boost::signals2::signal< void(const std::string &)> & `[`stream_log_sig`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a94a5d8012065314044cf580a9d3936ea)`()` | 
`public async_result `[`wait_for_stop`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa4939a7b3eb2933e167e38b99d0d1309)`()` | 
`public std::string `[`read_header`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad05d167a7fffdc24bf0f17bc5d0e6286)`()` | 
`public void `[`break_after`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa6c720f61e060f2049197e04c9500534)`(int number,int count)` | The breakpoint number number is not in effect until it has been hit count times. To see how this is reflected in the output of the �-break-list� command, see the description of the �-break-list� command below.
`public void `[`break_commands`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f4ad01b6da5a676a653c702d4f25a97)`(int number,const std::vector< std::string > & commands)` | Specifies the CLI commands that should be executed when breakpoint number is hit. The parameters command1 to commandN are the commands. If no command is specified, any previously-set commands are cleared. See Break Commands. Typical use of this functionality is tracing a program, that is, printing of values of some variables whenever breakpoint is hit and then continuing.
`public void `[`break_condition`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae4615fe557cf84f266fbf3ac38a46386)`(int number,const std::string & condition)` | Breakpoint number will stop the program only if the condition in expr is true. The condition becomes part of the �-break-list� output (see the description of the �-break-list� command below).
`public void `[`break_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1195f29e2be669a465c5353d79f0b3e7)`(int number)` | Delete the breakpoint(s) whose number(s) are specified in the argument list. This is obviously reflected in the breakpoint list.
`public void `[`break_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac3e8b3e2a5013cee0071ed8cae5803e9)`(const std::vector< int > & numbers)` | This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.
`public void `[`break_disable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad213ce0450d9626ccba23042721956aa)`(int number)` | Disable the named breakpoint(s). The field �enabled� in the break list is now set to �n� for the named breakpoint(s).
`public void `[`break_disable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa2eeb18b0472bb851a96ccbc28e3967b)`(const std::vector< int > & numbers)` | This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.
`public void `[`break_enable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af89a679a00d69984afaa976e34746daa)`(int number)` | Enable (previously disabled) breakpoint(s).
`public void `[`break_enable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a752b6577750d83fc42460b3c038733dd)`(const std::vector< int > & numbers)` | This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.
`public breakpoint `[`break_info`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa7256b4d7cea89cccfa4d78303070ce6)`(int number)` | 
`public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa8fca62b7f5b7a81c662e0b1865ef9c1)`(const linespec_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4c2c8defa3736288c5ad91c9dd23a6e5)`(const explicit_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a59cce1e2eeb152210c988590985ccc95)`(const address_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a48ca2e99ff01c3fb65ff75f1f7a45cf2)`(const std::string & location,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae52ba99b62382808851d371f33d72cb4)`(const std::string & format,const std::vector< std::string > & argument,const linespec_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1abe04c89683ec507cf9e6c8f6ee87fc43)`(const std::string & format,const std::vector< std::string > & argument,const explicit_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acc915291bd6b3e834ba94bd8950f8ed4)`(const std::string & format,const std::vector< std::string > & argument,const address_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1add237df2c5efbcf5c149c03d85c62ef1)`(const std::string & format,const std::vector< std::string > & argument,const boost::optional< std::string > & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` | 
`public std::vector< breakpoint > `[`break_list`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae488737a2aec17743d4931fbab51f15a)`()` | 
`public void `[`break_passcount`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad858d52a3e4fc9b696bbbee01ca8d109)`(std::size_t tracepoint_number,std::size_t passcount)` | 
`public watchpoint `[`break_watch`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a48ab825e47920263d286cbbe87534197)`(const std::string & expr,bool access,bool read)` | 
`public breakpoint `[`catch_load`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad525c095668bc93594b2e965c2e34914)`(const std::string regexp,bool temporary,bool disabled)` | 
`public breakpoint `[`catch_unload`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1ab4ee0754ff15d83e51b501d41d1577)`(const std::string regexp,bool temporary,bool disabled)` | 
`public breakpoint `[`catch_assert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8714c31d227d44f6329908ab102af4a6)`(const boost::optional< std::string > & condition,bool temporary,bool disabled)` | 
`public breakpoint `[`catch_exception`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a19eb0e702686602e92708e65c47cc7fb)`(const boost::optional< std::string > & condition,bool temporary,bool disabled)` | 
`public void `[`exec_arguments`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a40f69d5ed0bb4f03633e5b7c6ad4855f)`(const std::vector< std::string > & args)` | 
`public void `[`environment_cd`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6f509b9cf8bc620774ba54635d6f4e3b)`(const std::string path)` | 
`public std::string `[`environment_directory`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8a128f2d516075bfde453dfdd1069f5f)`(const std::vector< std::string > & path,bool reset)` | 
`public std::string `[`environment_path`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a335b38f2e31001388af05a2dd3f460b4)`(const std::vector< std::string > & path,bool reset)` | 
`public std::string `[`environment_pwd`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae90c4effbdfe5b32c4b56fbe9747b94c)`()` | 
`public thread_state `[`thread_info_`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a7772980b1ac290fdc0bdda17cae2698b)`(const boost::optional< int > & id)` | 
`public thread_id_list `[`thread_list_ids`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a3759292f54e58b79bdb2a1bc1e59ac59)`()` | 
`public struct thread_select `[`thread_select`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4e41366bfe58e58d0ab329d24e13cc10)`(int id)` | 
`public std::vector< struct ada_task_info > `[`ada_task_info`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6142d5efc86b4e4422b142bdbe8d78ef)`(const boost::optional< int > & task_id)` | 
`public void `[`exec_continue`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab0db7d17e0becb063e3d4e255eb28c5b)`(bool reverse,bool all)` | 
`public void `[`exec_continue`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac29acf873828699df9c220a45b57b104)`(bool reverse,int thread_group)` | 
`public void `[`exec_finish`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58ee2ce731385c5511677aff5d9c78a9)`(bool reverse)` | 
`public void `[`exec_interrupt`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae8a6f5651e6002d6e35eecdac65cf92a)`(bool all)` | 
`public void `[`exec_interrupt`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9735bafc713b2a7dbe9be31d934ebccd)`(int thread_group)` | 
`public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a82476a5ca47b4a61171f34ccfc5c9500)`(const std::string & location)` | 
`public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a295dcbe521fd90506791c1d9eb700e5f)`(const linespec_location & ls)` | 
`public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acdb0281c1742cdefa2f7f199bcf3dce9)`(const explicit_location & el)` | 
`public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0755e70dfc71e4e19a3b48d545f6bc1b)`(const address_location & al)` | 
`public void `[`exec_next`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae65df7915c049110979017a04897e7cb)`(bool reverse)` | 
`public void `[`exec_next_instruction`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa11396ac93cfa06b4e6d06fe07315f80)`(bool reverse)` | 
`public frame `[`exec_return`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9dd7e5fcaff624e7e3e67cfe8b3768e0)`(const boost::optional< std::string > & val)` | 
`public void `[`exec_run`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8fd6c276c526c6138447e500e1c35a68)`(bool start,bool all)` | 
`public void `[`exec_run`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a249eea3e7a128e3adef1292cd04640e3)`(bool start,int thread_group)` | 
`public void `[`exec_step`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a61da2810090a3cf7b176efb7b9d5f3a7)`(bool reverse)` | 
`public void `[`exec_step_instruction`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a2088f0544d2dfa2057480727e9f6f2be)`(bool reverse)` | 
`public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96ed59f6aefce53a529032e3503980be)`(const std::string & location)` | 
`public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae297ff6cda0b2b1185468b19f2c67e10)`(const linespec_location & ls)` | 
`public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a853fa959fc1f3ceac45a87458fac9699)`(const explicit_location & el)` | 
`public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4378e753e79a1db8b41ce23b8a62379c)`(const address_location & al)` | 
`public void `[`enable_frame_filters`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a02f6624596f601ab290df46c0b8d04ae)`()` | 
`public frame `[`stacke_info_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1c75b4035de6237126dcfbf8becb0199)`()` | 
`public std::size_t `[`stack_info_depth`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5abc0945e8f560f6e90f8f78747bf7b3)`()` | 
`public std::vector< frame > `[`stack_list_arguments`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9d703ac0d8f583ea500b1e99dc6c0c38)`(print_values print_values_,const boost::optional< std::pair< std::size_t, std::size_t >> & frame_range,bool no_frame_filters,bool skip_unavailable)` | 
`public std::vector< frame > `[`stack_list_frames`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a97a2c744249974deabe62de19a675d81)`(const boost::optional< std::pair< std::size_t, std::size_t >> & frame_range,bool no_frame_filters)` | 
`public std::vector< arg > `[`stack_list_locals`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aee1f0e89c7f421bbed358175736b0a47)`(print_values print_values_,bool no_frame_filters,bool skip_unavailable)` | 
`public std::vector< arg > `[`stack_list_variables`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aff716e336de1ff1b02c8ed2f28ad82cd)`(print_values print_values_,bool no_frame_filters,bool skip_unavailable)` | 
`public void `[`stack_select_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aecdfd39b7afc900c2a0499d01174c899)`(std::size_t framenum)` | 
`public void `[`enable_pretty_printing`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac55c2503a1def9ed1b3403bda2b878b1)`()` | 
`public varobj `[`var_create`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1adeb74c068b0714e100cf7187baab2b55)`(const std::string & expression,const boost::optional< std::string > & name,const boost::optional< std::uint64_t > & addr)` | 
`public varobj `[`var_create_floating`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab2af645cdaf7404ef2fd3d89870900c9)`(const std::string & expression,const boost::optional< std::string > & name)` | 
`public void `[`var_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a430aa2c9e3cc04b94148f22d28d5a30d)`(const std::string & name,bool leave_children)` | 
`public void `[`var_set_format`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4ac5d3aa8de9cf47e3c4e88605ac5c8a)`(const std::string & name,format_spec fs)` | 
`public format_spec `[`var_show_format`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a49ce1b1c7b4376116d0f5d0cebe04a07)`(const std::string & name)` | 
`public std::size_t `[`var_info_num_children`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af5af4bcabc95177bf6ddda546c4bd277)`(const std::string & name)` | 
`public std::vector< varobj > `[`var_list_children`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af874c4bbe9d65c5cd2c6816d646fe3ec)`(const std::string & name,const boost::optional< print_values > & print_values_,const boost::optional< std::pair< int, int >> & range)` | 
`public std::string `[`var_info_type`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad894299449ab2feed058de0394f9145e)`(const std::string & name)` | 
`public std::pair< std::string, std::string > `[`var_info_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1282ee79389713da7ee3f7022a5478a5)`(const std::string & name)` | 
`public std::string `[`var_info_path_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab4090d23eae0c6526b2bed434edb25dc)`(const std::string & name)` | 
`public std::vector< std::string > `[`var_show_attributes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad9254c39fb17335b58402eb288cb819d)`(const std::string & name)` | 
`public std::string `[`var_evaluate_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0dcaf2195c37217b0f0a1f86f28e982a)`(const std::string & name,const boost::optional< std::string > & format)` | 
`public std::string `[`var_assign`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a91f38baa9ab615ebb8f56aa5c209f631)`(const std::string & name,const std::string & expr)` | 
`public std::vector< varobj_update > `[`var_update`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0b7a5f408bd6d1a128be55c1ed4c5344)`(const boost::optional< std::string > & name,const boost::optional< print_values > & print_values_)` | 
`public void `[`var_set_frozen`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a580a0d5f0d290008864b3859fa29229a)`(const std::string & name,bool freeze)` | 
`public void `[`var_set_update_range`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab3d2fe37af2841ff5eec3fa3951aa39b)`(const std::string & name,int from,int to)` | 
`public void `[`var_set_visualizer`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a51da2897c92caa8fc5b3e7c560e57b29)`(const std::string & name,const boost::optional< std::string > & visualizer)` | 
`public void `[`var_set_default_visualizer`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8efa882ee55c7da229d2865622264f12)`(const std::string & name)` | 
`public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a2c0262856760b5941aaeb4c9ce9d590d)`(disassemble_mode de)` | 
`public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa949d07d033d77c3ce636ccfdf50a133)`(disassemble_mode de,std::size_t start_addr,std::size_t end_addr)` | 
`public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a55399ba1124a30ac6d88efa4fd42f86e)`(disassemble_mode de,const std::string & filename,std::size_t linenum,const boost::optional< int > & lines)` | 
`public std::string `[`data_evaluate_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a63e7321d91d2aa5bc862bc4d9e1de5cd)`(const std::string & expr)` | 
`public std::vector< std::string > `[`data_list_changed_registers`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a16bab700e2eba580f06c515b55b26843)`()` | 
`public std::vector< std::string > `[`data_list_register_names`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a30c0fbfa39fc31c3114d4a539ebb4351)`()` | 
`public std::vector< register_value > `[`data_list_register_values`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad4fbefcd8d92e83a151074c7ed0a8eb2)`(format_spec fmt,const boost::optional< std::vector< int >> & regno,bool skip_unavaible)` | 
`public read_memory `[`data_read_memory`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a7f2c40555ab56df9beaa3f6c8aa89f68)`(const std::string & address,std::size_t word_size,std::size_t nr_rows,std::size_t nr_cols,const boost::optional< int > & byte_offset,const boost::optional< char > & aschar)` | 
`public std::vector< read_memory_bytes > `[`data_read_memory_bytes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acbacefa4639982cddcbdbe6f5ba97e05)`(const std::string & address,std::size_t count,const boost::optional< int > & offset)` | 
`public void `[`data_write_memory_bytes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6b778639ca78601dad3ecf568a68f3a9)`(const std::string & address,const std::vector< std::uint8_t > & contents,const boost::optional< std::size_t > & count)` | 
`public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9b91d788cfc13c842e1b5adad7b4a192)`(boost::none_t)` | 
`public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac14a8fe012495f7c69af6e94ff07bfb9)`(const std::string &)` | 
`public boost::optional< found_tracepoint > `[`trace_find_by_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a751e9ffd4e286c2b0d6560ae3b79c48b)`(int frame)` | 
`public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8da106f09426c3aa34d1ccc3d7fc75f5)`(int number)` | 
`public boost::optional< found_tracepoint > `[`trace_find_at`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aee20fd0e07e4ce0bff0072368c5b2f3a)`(std::uint64_t addr)` | 
`public boost::optional< found_tracepoint > `[`trace_find_inside`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a00740393b922a8a5b574274f5ff98cbf)`(std::uint64_t start,std::uint64_t end)` | 
`public boost::optional< found_tracepoint > `[`trace_find_outside`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1ff4ad7b31f2a3032144f2384fb846bc)`(std::uint64_t start,std::uint64_t end)` | 
`public boost::optional< found_tracepoint > `[`trace_find_line`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae73d1246cdbf3ef1add59628a75082d2)`(std::size_t & line,const boost::optional< std::string > & file)` | 
`public void `[`trace_define_variable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa808a44266b3fe9258e087042007271a)`(const std::string & name,const boost::optional< std::string > & value)` | 
`public traceframe_collection `[`trace_frame_collected`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab9051465853d935b77ad9fd3f448d568)`(const boost::optional< std::string > & var_pval,const boost::optional< std::string > & comp_pval,const boost::optional< std::string > & regformat,bool memory_contents)` | 
`public std::vector< trace_variable > `[`trace_list_variables`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58c2bca146ace2ec18ec3b75e1426db0)`()` | 
`public void `[`trace_save`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4791cf206abe31a6481c3b81d0498d50)`(const std::string & filename,bool remote)` | 
`public void `[`trace_start`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f2b9936f24ed0912289964c035013a9)`()` | 
`public void `[`trace_stop`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa75bf6122fe5423a9696942ed762e935)`()` | 
`public struct trace_status `[`trace_status`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af734c1ff55fc00b4eda628014199fdc3)`()` | 
`public std::vector< symbol_line > `[`symbol_list_lines`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96a355b4ec46f1ae544ad807e4c85a56)`(const std::string & filename)` | 
`public void `[`file_exec_and_symbols`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6c57ad9d7f0b479617ffe7ae52f433cf)`(const std::string & file)` | 
`public void `[`file_exec_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a173c64196c8de6d0bbb9905a1db9a851)`(const std::string & file)` | 
`public source_info `[`file_list_exec_source_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4980cbd64b764e76fa1d748c7b6ad14a)`()` | 
`public std::vector< source_info > `[`file_list_exec_source_files`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a512dbe6e2965db091886626454345464)`()` | 
`public void `[`file_symbol_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a03c07c874c9e861c4e1407f164be5441)`(const std::string & file)` | 
`public download_info `[`target_download`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e2ea0fbcfd98d661d153dffda0d9064)`()` | 
`public template<>`  <br/>`inline download_info `[`target_download`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aaf413655d0dc82c91159dc35e501ce78)`(Func && f)` | 
`public connection_notification `[`target_select`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab64ac1bd9c0085d64bb99b5d5d5136af)`(const std::string & type,const std::vector< std::string > & args)` | 
`public inline connection_notification `[`target_select_core`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a21624680e6b405f68da38f0a3e095bd6)`(const std::string & filename)` | 
`public inline connection_notification `[`target_select_exec`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a514e9b531ba039f7aa310acd3330ac12)`(const std::string & filename,const std::vector< std::string > & args)` | 
`public inline connection_notification `[`target_select_extended_remote`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a62b76cc61b8faa435e0dff2292aa5ff3)`(const std::string & medium)` | 
`public inline connection_notification `[`target_select_native`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac17788eb198787fd77653673b7b91d92)`(const std::string & filename,const std::vector< std::string > & args)` | 
`public inline connection_notification `[`target_select_record`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a447138d679333af23bec3e33fd71cb0c)`()` | 
`public inline connection_notification `[`target_select_record_btrace`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae0876e3f00e396330e483d332029dbf4)`()` | 
`public inline connection_notification `[`target_select_record_core`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8cd1eba4cec7d2a3042fe245fa93ab4d)`()` | 
`public inline connection_notification `[`target_select_record_full`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58e1f59fb84d57b7dd96084dbd8b6e2f)`()` | 
`public inline connection_notification `[`target_select_remote`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4ddfae62cbfe9925f4663f4218e0069e)`(const std::string & medium)` | 
`public inline connection_notification `[`target_select_tfile`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a44b2ff5720aca67c3852f70ce545cc48)`(const std::string & file)` | 
`public void `[`target_file_put`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8f52c853eec20f2bdfa076bf851f70dc)`(const std::string & hostfile,const std::string & targetfile)` | 
`public void `[`target_file_get`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a30184318b740484c8baafda747a4c7fb)`(const std::string & targetfile,const std::string & hostfile)` | 
`public void `[`target_file_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aaa149c54b92d3955ef0764c93e99325a)`(const std::string & targetfile)` | 
`public std::vector< info_ada_exception > `[`info_ada_exceptions`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5cea576f5374790936d0e55ae17ca04e)`(const std::string & regexp)` | 
`public bool `[`info_gdb_mi_command`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8758ebd00c8b919a00a31eaa13faaabc)`(const std::string & cmd_name)` | 
`public std::vector< std::string > `[`list_features`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab5979e1cd738d1b65b7186964e32f879)`()` | 
`public std::vector< std::string > `[`list_target_features`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e92cf18226eae978f4a2e3fe81d4167)`()` | 
`public void `[`gdb_exit`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acba886e6c872aad6d89dfb4a2025862b)`()` | 
`public void `[`gdb_set`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac78b9295c679afefb1d89f19326ab029)`(const std::string & name,const std::string & value)` | 
`public std::string `[`gdb_show`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0fe33bff381d16448d1928e8c7ac46ed)`(const std::string & name)` | 
`public std::string `[`gdb_version`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acd6e38c3b5c1914919be3c438ed073ae)`()` | 
`public std::vector< groups > `[`list_thread_groups`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa91a3e973d9bc66a3c25fad189717bb5)`(bool available,boost::optional< int > recurse,std::vector< int > groups)` | Lists thread groups (see [Thread groups](https://sourceware.org/gdb/onlinedocs/gdb/Thread-groups.html#Thread-groups). When a single thread group is passed as the argument, lists the children of that group. When several thread group are passed, lists information about those thread groups. Without any parameters, lists information about all top-level thread groups.
`public std::vector< std::vector< std::string > > `[`info_os`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f133767a390f14766d35c5d65ffc737)`(const boost::optional< std::string > & type)` | If no argument is supplied, the command returns a table of available operating-system-specific information types. If one of these types is supplied as an argument type, then the command returns a table of data of that type. The types of information available depend on the target operating system. 
`public std::string `[`add_inferior`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a83feb8e0a2fe5f8c3a556e4509206a60)`()` | Creates a new inferior (see [Inferiors and Programs](https://sourceware.org/gdb/onlinedocs/gdb/Inferiors-and-Programs.html#Inferiors-and-Programs)). The created inferior is not associated with any executable. Such association may be established with the �-file-exec-and-symbols� command (see [GDB/MI File Commands](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI-File-Commands.html#GDB_002fMI-File-Commands)). The command response has a single field, �inferior�, whose value is the identifier of the thread group corresponding to the new inferior. 
`public void `[`interpreter_exec`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a20e2e7c2ad24295045b14d0c63bfd09a)`(const std::string & interpreter,const std::string & command)` | Execute the specified command in the given interpreter.
`public void `[`inferior_tty_set`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af41021914b526d14fe754b393dad108a)`(const std::string & terminal)` | Set terminal for future runs of the program being debugged.
`public std::string `[`inferior_tty_show`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96e61d8006caa7c1f12182db612f8e34)`()` | Show terminal for future runs of program being debugged.
`public void `[`enable_timings`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6c0bf3e6ba6194b063e369141fd58ffa)`(bool enable)` | Toggle the printing of the wallclock, user and system times for an MI command as a field in its output. This command is to help frontend developers optimize the performance of their code. The default argument is true.

## Members

#### `public async_record_handler_t `[`async_record_handler`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac6bb7407d2e855a895bd49f078075d2e) 

#### `public  `[`interpreter`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e6bdfd47eded38581141d82665271ee)`(boost::process::async_pipe & out,boost::process::async_pipe & in,boost::asio::yield_context & yield_,std::ostream & fwd)` 

#### `public inline boost::signals2::signal< void(const std::string &)> & `[`stream_console_sig`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4b0dd9d12ce1b82db9b7f0cef87d945f)`()` 

#### `public inline boost::signals2::signal< void(const std::string &)> & `[`stream_log_sig`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a94a5d8012065314044cf580a9d3936ea)`()` 

#### `public async_result `[`wait_for_stop`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa4939a7b3eb2933e167e38b99d0d1309)`()` 

#### `public std::string `[`read_header`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad05d167a7fffdc24bf0f17bc5d0e6286)`()` 

#### `public void `[`break_after`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa6c720f61e060f2049197e04c9500534)`(int number,int count)` 

The breakpoint number number is not in effect until it has been hit count times. To see how this is reflected in the output of the �-break-list� command, see the description of the �-break-list� command below.

#### `public void `[`break_commands`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f4ad01b6da5a676a653c702d4f25a97)`(int number,const std::vector< std::string > & commands)` 

Specifies the CLI commands that should be executed when breakpoint number is hit. The parameters command1 to commandN are the commands. If no command is specified, any previously-set commands are cleared. See Break Commands. Typical use of this functionality is tracing a program, that is, printing of values of some variables whenever breakpoint is hit and then continuing.

#### `public void `[`break_condition`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae4615fe557cf84f266fbf3ac38a46386)`(int number,const std::string & condition)` 

Breakpoint number will stop the program only if the condition in expr is true. The condition becomes part of the �-break-list� output (see the description of the �-break-list� command below).

#### `public void `[`break_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1195f29e2be669a465c5353d79f0b3e7)`(int number)` 

Delete the breakpoint(s) whose number(s) are specified in the argument list. This is obviously reflected in the breakpoint list.

#### `public void `[`break_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac3e8b3e2a5013cee0071ed8cae5803e9)`(const std::vector< int > & numbers)` 

This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.

#### `public void `[`break_disable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad213ce0450d9626ccba23042721956aa)`(int number)` 

Disable the named breakpoint(s). The field �enabled� in the break list is now set to �n� for the named breakpoint(s).

#### `public void `[`break_disable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa2eeb18b0472bb851a96ccbc28e3967b)`(const std::vector< int > & numbers)` 

This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.

#### `public void `[`break_enable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af89a679a00d69984afaa976e34746daa)`(int number)` 

Enable (previously disabled) breakpoint(s).

#### `public void `[`break_enable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a752b6577750d83fc42460b3c038733dd)`(const std::vector< int > & numbers)` 

This is an overloaded member function, provided for convenience. It differs from the above function only in what argument(s) it accepts.

#### `public breakpoint `[`break_info`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa7256b4d7cea89cccfa4d78303070ce6)`(int number)` 

#### `public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa8fca62b7f5b7a81c662e0b1865ef9c1)`(const linespec_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4c2c8defa3736288c5ad91c9dd23a6e5)`(const explicit_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a59cce1e2eeb152210c988590985ccc95)`(const address_location & exp,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public std::vector< breakpoint > `[`break_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a48ca2e99ff01c3fb65ff75f1f7a45cf2)`(const std::string & location,bool temporary,bool hardware,bool pending,bool disabled,bool tracepoint,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae52ba99b62382808851d371f33d72cb4)`(const std::string & format,const std::vector< std::string > & argument,const linespec_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1abe04c89683ec507cf9e6c8f6ee87fc43)`(const std::string & format,const std::vector< std::string > & argument,const explicit_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acc915291bd6b3e834ba94bd8950f8ed4)`(const std::string & format,const std::vector< std::string > & argument,const address_location & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public breakpoint `[`dprintf_insert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1add237df2c5efbcf5c149c03d85c62ef1)`(const std::string & format,const std::vector< std::string > & argument,const boost::optional< std::string > & location,bool temporary,bool pending,bool disabled,const boost::optional< std::string > & condition,const boost::optional< int > & ignore_count,const boost::optional< int > & thread_id)` 

#### `public std::vector< breakpoint > `[`break_list`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae488737a2aec17743d4931fbab51f15a)`()` 

#### `public void `[`break_passcount`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad858d52a3e4fc9b696bbbee01ca8d109)`(std::size_t tracepoint_number,std::size_t passcount)` 

#### `public watchpoint `[`break_watch`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a48ab825e47920263d286cbbe87534197)`(const std::string & expr,bool access,bool read)` 

#### `public breakpoint `[`catch_load`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad525c095668bc93594b2e965c2e34914)`(const std::string regexp,bool temporary,bool disabled)` 

#### `public breakpoint `[`catch_unload`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1ab4ee0754ff15d83e51b501d41d1577)`(const std::string regexp,bool temporary,bool disabled)` 

#### `public breakpoint `[`catch_assert`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8714c31d227d44f6329908ab102af4a6)`(const boost::optional< std::string > & condition,bool temporary,bool disabled)` 

#### `public breakpoint `[`catch_exception`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a19eb0e702686602e92708e65c47cc7fb)`(const boost::optional< std::string > & condition,bool temporary,bool disabled)` 

#### `public void `[`exec_arguments`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a40f69d5ed0bb4f03633e5b7c6ad4855f)`(const std::vector< std::string > & args)` 

#### `public void `[`environment_cd`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6f509b9cf8bc620774ba54635d6f4e3b)`(const std::string path)` 

#### `public std::string `[`environment_directory`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8a128f2d516075bfde453dfdd1069f5f)`(const std::vector< std::string > & path,bool reset)` 

#### `public std::string `[`environment_path`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a335b38f2e31001388af05a2dd3f460b4)`(const std::vector< std::string > & path,bool reset)` 

#### `public std::string `[`environment_pwd`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae90c4effbdfe5b32c4b56fbe9747b94c)`()` 

#### `public thread_state `[`thread_info_`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a7772980b1ac290fdc0bdda17cae2698b)`(const boost::optional< int > & id)` 

#### `public thread_id_list `[`thread_list_ids`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a3759292f54e58b79bdb2a1bc1e59ac59)`()` 

#### `public struct thread_select `[`thread_select`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4e41366bfe58e58d0ab329d24e13cc10)`(int id)` 

#### `public std::vector< struct ada_task_info > `[`ada_task_info`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6142d5efc86b4e4422b142bdbe8d78ef)`(const boost::optional< int > & task_id)` 

#### `public void `[`exec_continue`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab0db7d17e0becb063e3d4e255eb28c5b)`(bool reverse,bool all)` 

#### `public void `[`exec_continue`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac29acf873828699df9c220a45b57b104)`(bool reverse,int thread_group)` 

#### `public void `[`exec_finish`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58ee2ce731385c5511677aff5d9c78a9)`(bool reverse)` 

#### `public void `[`exec_interrupt`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae8a6f5651e6002d6e35eecdac65cf92a)`(bool all)` 

#### `public void `[`exec_interrupt`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9735bafc713b2a7dbe9be31d934ebccd)`(int thread_group)` 

#### `public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a82476a5ca47b4a61171f34ccfc5c9500)`(const std::string & location)` 

#### `public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a295dcbe521fd90506791c1d9eb700e5f)`(const linespec_location & ls)` 

#### `public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acdb0281c1742cdefa2f7f199bcf3dce9)`(const explicit_location & el)` 

#### `public void `[`exec_jump`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0755e70dfc71e4e19a3b48d545f6bc1b)`(const address_location & al)` 

#### `public void `[`exec_next`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae65df7915c049110979017a04897e7cb)`(bool reverse)` 

#### `public void `[`exec_next_instruction`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa11396ac93cfa06b4e6d06fe07315f80)`(bool reverse)` 

#### `public frame `[`exec_return`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9dd7e5fcaff624e7e3e67cfe8b3768e0)`(const boost::optional< std::string > & val)` 

#### `public void `[`exec_run`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8fd6c276c526c6138447e500e1c35a68)`(bool start,bool all)` 

#### `public void `[`exec_run`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a249eea3e7a128e3adef1292cd04640e3)`(bool start,int thread_group)` 

#### `public void `[`exec_step`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a61da2810090a3cf7b176efb7b9d5f3a7)`(bool reverse)` 

#### `public void `[`exec_step_instruction`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a2088f0544d2dfa2057480727e9f6f2be)`(bool reverse)` 

#### `public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96ed59f6aefce53a529032e3503980be)`(const std::string & location)` 

#### `public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae297ff6cda0b2b1185468b19f2c67e10)`(const linespec_location & ls)` 

#### `public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a853fa959fc1f3ceac45a87458fac9699)`(const explicit_location & el)` 

#### `public void `[`exec_until`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4378e753e79a1db8b41ce23b8a62379c)`(const address_location & al)` 

#### `public void `[`enable_frame_filters`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a02f6624596f601ab290df46c0b8d04ae)`()` 

#### `public frame `[`stacke_info_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1c75b4035de6237126dcfbf8becb0199)`()` 

#### `public std::size_t `[`stack_info_depth`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5abc0945e8f560f6e90f8f78747bf7b3)`()` 

#### `public std::vector< frame > `[`stack_list_arguments`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9d703ac0d8f583ea500b1e99dc6c0c38)`(print_values print_values_,const boost::optional< std::pair< std::size_t, std::size_t >> & frame_range,bool no_frame_filters,bool skip_unavailable)` 

#### `public std::vector< frame > `[`stack_list_frames`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a97a2c744249974deabe62de19a675d81)`(const boost::optional< std::pair< std::size_t, std::size_t >> & frame_range,bool no_frame_filters)` 

#### `public std::vector< arg > `[`stack_list_locals`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aee1f0e89c7f421bbed358175736b0a47)`(print_values print_values_,bool no_frame_filters,bool skip_unavailable)` 

#### `public std::vector< arg > `[`stack_list_variables`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aff716e336de1ff1b02c8ed2f28ad82cd)`(print_values print_values_,bool no_frame_filters,bool skip_unavailable)` 

#### `public void `[`stack_select_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aecdfd39b7afc900c2a0499d01174c899)`(std::size_t framenum)` 

#### `public void `[`enable_pretty_printing`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac55c2503a1def9ed1b3403bda2b878b1)`()` 

#### `public varobj `[`var_create`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1adeb74c068b0714e100cf7187baab2b55)`(const std::string & expression,const boost::optional< std::string > & name,const boost::optional< std::uint64_t > & addr)` 

#### `public varobj `[`var_create_floating`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab2af645cdaf7404ef2fd3d89870900c9)`(const std::string & expression,const boost::optional< std::string > & name)` 

#### `public void `[`var_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a430aa2c9e3cc04b94148f22d28d5a30d)`(const std::string & name,bool leave_children)` 

#### `public void `[`var_set_format`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4ac5d3aa8de9cf47e3c4e88605ac5c8a)`(const std::string & name,format_spec fs)` 

#### `public format_spec `[`var_show_format`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a49ce1b1c7b4376116d0f5d0cebe04a07)`(const std::string & name)` 

#### `public std::size_t `[`var_info_num_children`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af5af4bcabc95177bf6ddda546c4bd277)`(const std::string & name)` 

#### `public std::vector< varobj > `[`var_list_children`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af874c4bbe9d65c5cd2c6816d646fe3ec)`(const std::string & name,const boost::optional< print_values > & print_values_,const boost::optional< std::pair< int, int >> & range)` 

#### `public std::string `[`var_info_type`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad894299449ab2feed058de0394f9145e)`(const std::string & name)` 

#### `public std::pair< std::string, std::string > `[`var_info_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1282ee79389713da7ee3f7022a5478a5)`(const std::string & name)` 

#### `public std::string `[`var_info_path_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab4090d23eae0c6526b2bed434edb25dc)`(const std::string & name)` 

#### `public std::vector< std::string > `[`var_show_attributes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad9254c39fb17335b58402eb288cb819d)`(const std::string & name)` 

#### `public std::string `[`var_evaluate_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0dcaf2195c37217b0f0a1f86f28e982a)`(const std::string & name,const boost::optional< std::string > & format)` 

#### `public std::string `[`var_assign`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a91f38baa9ab615ebb8f56aa5c209f631)`(const std::string & name,const std::string & expr)` 

#### `public std::vector< varobj_update > `[`var_update`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0b7a5f408bd6d1a128be55c1ed4c5344)`(const boost::optional< std::string > & name,const boost::optional< print_values > & print_values_)` 

#### `public void `[`var_set_frozen`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a580a0d5f0d290008864b3859fa29229a)`(const std::string & name,bool freeze)` 

#### `public void `[`var_set_update_range`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab3d2fe37af2841ff5eec3fa3951aa39b)`(const std::string & name,int from,int to)` 

#### `public void `[`var_set_visualizer`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a51da2897c92caa8fc5b3e7c560e57b29)`(const std::string & name,const boost::optional< std::string > & visualizer)` 

#### `public void `[`var_set_default_visualizer`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8efa882ee55c7da229d2865622264f12)`(const std::string & name)` 

#### `public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a2c0262856760b5941aaeb4c9ce9d590d)`(disassemble_mode de)` 

#### `public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa949d07d033d77c3ce636ccfdf50a133)`(disassemble_mode de,std::size_t start_addr,std::size_t end_addr)` 

#### `public src_and_asm_line `[`data_disassemble`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a55399ba1124a30ac6d88efa4fd42f86e)`(disassemble_mode de,const std::string & filename,std::size_t linenum,const boost::optional< int > & lines)` 

#### `public std::string `[`data_evaluate_expression`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a63e7321d91d2aa5bc862bc4d9e1de5cd)`(const std::string & expr)` 

#### `public std::vector< std::string > `[`data_list_changed_registers`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a16bab700e2eba580f06c515b55b26843)`()` 

#### `public std::vector< std::string > `[`data_list_register_names`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a30c0fbfa39fc31c3114d4a539ebb4351)`()` 

#### `public std::vector< register_value > `[`data_list_register_values`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ad4fbefcd8d92e83a151074c7ed0a8eb2)`(format_spec fmt,const boost::optional< std::vector< int >> & regno,bool skip_unavaible)` 

#### `public read_memory `[`data_read_memory`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a7f2c40555ab56df9beaa3f6c8aa89f68)`(const std::string & address,std::size_t word_size,std::size_t nr_rows,std::size_t nr_cols,const boost::optional< int > & byte_offset,const boost::optional< char > & aschar)` 

#### `public std::vector< read_memory_bytes > `[`data_read_memory_bytes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acbacefa4639982cddcbdbe6f5ba97e05)`(const std::string & address,std::size_t count,const boost::optional< int > & offset)` 

#### `public void `[`data_write_memory_bytes`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6b778639ca78601dad3ecf568a68f3a9)`(const std::string & address,const std::vector< std::uint8_t > & contents,const boost::optional< std::size_t > & count)` 

#### `public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a9b91d788cfc13c842e1b5adad7b4a192)`(boost::none_t)` 

#### `public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac14a8fe012495f7c69af6e94ff07bfb9)`(const std::string &)` 

#### `public boost::optional< found_tracepoint > `[`trace_find_by_frame`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a751e9ffd4e286c2b0d6560ae3b79c48b)`(int frame)` 

#### `public boost::optional< found_tracepoint > `[`trace_find`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8da106f09426c3aa34d1ccc3d7fc75f5)`(int number)` 

#### `public boost::optional< found_tracepoint > `[`trace_find_at`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aee20fd0e07e4ce0bff0072368c5b2f3a)`(std::uint64_t addr)` 

#### `public boost::optional< found_tracepoint > `[`trace_find_inside`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a00740393b922a8a5b574274f5ff98cbf)`(std::uint64_t start,std::uint64_t end)` 

#### `public boost::optional< found_tracepoint > `[`trace_find_outside`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a1ff4ad7b31f2a3032144f2384fb846bc)`(std::uint64_t start,std::uint64_t end)` 

#### `public boost::optional< found_tracepoint > `[`trace_find_line`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae73d1246cdbf3ef1add59628a75082d2)`(std::size_t & line,const boost::optional< std::string > & file)` 

#### `public void `[`trace_define_variable`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa808a44266b3fe9258e087042007271a)`(const std::string & name,const boost::optional< std::string > & value)` 

#### `public traceframe_collection `[`trace_frame_collected`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab9051465853d935b77ad9fd3f448d568)`(const boost::optional< std::string > & var_pval,const boost::optional< std::string > & comp_pval,const boost::optional< std::string > & regformat,bool memory_contents)` 

#### `public std::vector< trace_variable > `[`trace_list_variables`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58c2bca146ace2ec18ec3b75e1426db0)`()` 

#### `public void `[`trace_save`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4791cf206abe31a6481c3b81d0498d50)`(const std::string & filename,bool remote)` 

#### `public void `[`trace_start`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f2b9936f24ed0912289964c035013a9)`()` 

#### `public void `[`trace_stop`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa75bf6122fe5423a9696942ed762e935)`()` 

#### `public struct trace_status `[`trace_status`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af734c1ff55fc00b4eda628014199fdc3)`()` 

#### `public std::vector< symbol_line > `[`symbol_list_lines`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96a355b4ec46f1ae544ad807e4c85a56)`(const std::string & filename)` 

#### `public void `[`file_exec_and_symbols`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6c57ad9d7f0b479617ffe7ae52f433cf)`(const std::string & file)` 

#### `public void `[`file_exec_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a173c64196c8de6d0bbb9905a1db9a851)`(const std::string & file)` 

#### `public source_info `[`file_list_exec_source_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4980cbd64b764e76fa1d748c7b6ad14a)`()` 

#### `public std::vector< source_info > `[`file_list_exec_source_files`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a512dbe6e2965db091886626454345464)`()` 

#### `public void `[`file_symbol_file`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a03c07c874c9e861c4e1407f164be5441)`(const std::string & file)` 

#### `public download_info `[`target_download`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e2ea0fbcfd98d661d153dffda0d9064)`()` 

#### `public template<>`  <br/>`inline download_info `[`target_download`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aaf413655d0dc82c91159dc35e501ce78)`(Func && f)` 

#### `public connection_notification `[`target_select`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab64ac1bd9c0085d64bb99b5d5d5136af)`(const std::string & type,const std::vector< std::string > & args)` 

#### `public inline connection_notification `[`target_select_core`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a21624680e6b405f68da38f0a3e095bd6)`(const std::string & filename)` 

#### `public inline connection_notification `[`target_select_exec`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a514e9b531ba039f7aa310acd3330ac12)`(const std::string & filename,const std::vector< std::string > & args)` 

#### `public inline connection_notification `[`target_select_extended_remote`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a62b76cc61b8faa435e0dff2292aa5ff3)`(const std::string & medium)` 

#### `public inline connection_notification `[`target_select_native`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac17788eb198787fd77653673b7b91d92)`(const std::string & filename,const std::vector< std::string > & args)` 

#### `public inline connection_notification `[`target_select_record`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a447138d679333af23bec3e33fd71cb0c)`()` 

#### `public inline connection_notification `[`target_select_record_btrace`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ae0876e3f00e396330e483d332029dbf4)`()` 

#### `public inline connection_notification `[`target_select_record_core`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8cd1eba4cec7d2a3042fe245fa93ab4d)`()` 

#### `public inline connection_notification `[`target_select_record_full`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a58e1f59fb84d57b7dd96084dbd8b6e2f)`()` 

#### `public inline connection_notification `[`target_select_remote`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4ddfae62cbfe9925f4663f4218e0069e)`(const std::string & medium)` 

#### `public inline connection_notification `[`target_select_tfile`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a44b2ff5720aca67c3852f70ce545cc48)`(const std::string & file)` 

#### `public void `[`target_file_put`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8f52c853eec20f2bdfa076bf851f70dc)`(const std::string & hostfile,const std::string & targetfile)` 

#### `public void `[`target_file_get`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a30184318b740484c8baafda747a4c7fb)`(const std::string & targetfile,const std::string & hostfile)` 

#### `public void `[`target_file_delete`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aaa149c54b92d3955ef0764c93e99325a)`(const std::string & targetfile)` 

#### `public std::vector< info_ada_exception > `[`info_ada_exceptions`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5cea576f5374790936d0e55ae17ca04e)`(const std::string & regexp)` 

#### `public bool `[`info_gdb_mi_command`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a8758ebd00c8b919a00a31eaa13faaabc)`(const std::string & cmd_name)` 

#### `public std::vector< std::string > `[`list_features`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ab5979e1cd738d1b65b7186964e32f879)`()` 

#### `public std::vector< std::string > `[`list_target_features`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a5e92cf18226eae978f4a2e3fe81d4167)`()` 

#### `public void `[`gdb_exit`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acba886e6c872aad6d89dfb4a2025862b)`()` 

#### `public void `[`gdb_set`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1ac78b9295c679afefb1d89f19326ab029)`(const std::string & name,const std::string & value)` 

#### `public std::string `[`gdb_show`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a0fe33bff381d16448d1928e8c7ac46ed)`(const std::string & name)` 

#### `public std::string `[`gdb_version`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1acd6e38c3b5c1914919be3c438ed073ae)`()` 

#### `public std::vector< groups > `[`list_thread_groups`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1aa91a3e973d9bc66a3c25fad189717bb5)`(bool available,boost::optional< int > recurse,std::vector< int > groups)` 

Lists thread groups (see [Thread groups](https://sourceware.org/gdb/onlinedocs/gdb/Thread-groups.html#Thread-groups). When a single thread group is passed as the argument, lists the children of that group. When several thread group are passed, lists information about those thread groups. Without any parameters, lists information about all top-level thread groups.

Normally, thread groups that are being debugged are reported. With the �available� option, gdb reports thread groups available on the target.

The output of this command may have either a �threads� result or a �groups� result. The �thread� result has a list of tuples as value, with each tuple describing a thread (see [GDB/MI Thread Information](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI-Thread-Information.html#GDB_002fMI-Thread-Information)). The �groups� result has a list of tuples as value, each tuple describing a thread group. If top-level groups are requested (that is, no parameter is passed), or when several groups are passed, the output always has a �groups� result. The format of the �group� result is described below.

To reduce the number of roundtrips it's possible to list thread groups together with their children, by passing the �recurse� option and the recursion depth. Presently, only recursion depth of 1 is permitted. If this option is present, then every reported thread group will also include its children, either as �group� or �threads� field.

In general, any combination of option and parameters is permitted, with the following caveats:

* When a single thread group is passed, the output will typically be the �threads� result. Because threads may not contain anything, the �recurse� option will be ignored.

* When the �available� option is passed, limited information may be available. In particular, the list of threads of a process might be inaccessible. Further, specifying specific thread groups might not give any performance advantage over listing all thread groups. The frontend should assume that �-list-thread-groups available� is always an expensive operation and cache the results.

#### `public std::vector< std::vector< std::string > > `[`info_os`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a4f133767a390f14766d35c5d65ffc737)`(const boost::optional< std::string > & type)` 

If no argument is supplied, the command returns a table of available operating-system-specific information types. If one of these types is supplied as an argument type, then the command returns a table of data of that type. The types of information available depend on the target operating system. 
#### Parameters
* `type` The type of information to be obtained. 

#### Returns
A table, in which the first row is the

#### `public std::string `[`add_inferior`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a83feb8e0a2fe5f8c3a556e4509206a60)`()` 

Creates a new inferior (see [Inferiors and Programs](https://sourceware.org/gdb/onlinedocs/gdb/Inferiors-and-Programs.html#Inferiors-and-Programs)). The created inferior is not associated with any executable. Such association may be established with the �-file-exec-and-symbols� command (see [GDB/MI File Commands](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI-File-Commands.html#GDB_002fMI-File-Commands)). The command response has a single field, �inferior�, whose value is the identifier of the thread group corresponding to the new inferior. 
#### Returns

#### `public void `[`interpreter_exec`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a20e2e7c2ad24295045b14d0c63bfd09a)`(const std::string & interpreter,const std::string & command)` 

Execute the specified command in the given interpreter.

#### `public void `[`inferior_tty_set`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1af41021914b526d14fe754b393dad108a)`(const std::string & terminal)` 

Set terminal for future runs of the program being debugged.

#### `public std::string `[`inferior_tty_show`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a96e61d8006caa7c1f12182db612f8e34)`()` 

Show terminal for future runs of program being debugged.

#### `public void `[`enable_timings`](#classmetal_1_1gdb_1_1mi2_1_1interpreter_1a6c0bf3e6ba6194b063e369141fd58ffa)`(bool enable)` 

Toggle the printing of the wallclock, user and system times for an MI command as a field in its output. This command is to help frontend developers optimize the performance of their code. The default argument is true.

# class `metal::gdb::mi2::session` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`session`](#classmetal_1_1gdb_1_1mi2_1_1session_1a31cbe42ed492b022ec2bc99d3fa5c83a)`(boost::process::async_pipe & out,boost::process::async_pipe & in)` | 
`public void `[`communicate`](#classmetal_1_1gdb_1_1mi2_1_1session_1af6056e283d9e907bca5de581efea3af2)`(boost::asio::yield_context & yield_)` | 
`public void `[`communicate`](#classmetal_1_1gdb_1_1mi2_1_1session_1a88ccd7af0509fd512e868d2fd3410987)`(const std::string & in,boost::asio::yield_context & yield_)` | 
`public void `[`handle`](#classmetal_1_1gdb_1_1mi2_1_1session_1a629c3c1ca6772bbde5a71b1c2242948d)`()` | 
`public void `[`operator()`](#classmetal_1_1gdb_1_1mi2_1_1session_1a370ff4501b3b45a481f7208f8b9dfb05)`(boost::asio::yield_context & yield_)` | 
`public void `[`exit`](#classmetal_1_1gdb_1_1mi2_1_1session_1a7ff00c05dbb944eb7acaa0764ab646af)`()` | 

## Members

#### `public inline  `[`session`](#classmetal_1_1gdb_1_1mi2_1_1session_1a31cbe42ed492b022ec2bc99d3fa5c83a)`(boost::process::async_pipe & out,boost::process::async_pipe & in)` 

#### `public void `[`communicate`](#classmetal_1_1gdb_1_1mi2_1_1session_1af6056e283d9e907bca5de581efea3af2)`(boost::asio::yield_context & yield_)` 

#### `public void `[`communicate`](#classmetal_1_1gdb_1_1mi2_1_1session_1a88ccd7af0509fd512e868d2fd3410987)`(const std::string & in,boost::asio::yield_context & yield_)` 

#### `public void `[`handle`](#classmetal_1_1gdb_1_1mi2_1_1session_1a629c3c1ca6772bbde5a71b1c2242948d)`()` 

#### `public void `[`operator()`](#classmetal_1_1gdb_1_1mi2_1_1session_1a370ff4501b3b45a481f7208f8b9dfb05)`(boost::asio::yield_context & yield_)` 

#### `public void `[`exit`](#classmetal_1_1gdb_1_1mi2_1_1session_1a7ff00c05dbb944eb7acaa0764ab646af)`()` 

# struct `metal::gdb::mi2::ada_task_info` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::string > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1aa898ff5deb31a2b7b343780e3393c236) | 
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a37f3ee00183a38fa99fb33ef062b08e3) | 
`public int `[`task_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a6b4df2984c6a3e3f06510b108010b23b) | 
`public boost::optional< int > `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a7a0f548c0b3382e1a60ffb801a8705e9) | 
`public boost::optional< int > `[`parent_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a2c97e616457bbdc9e0e9e7636d5ce4dc) | 
`public int `[`priority`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1abe704dde6febb302953cbbd5db1abcbe) | 
`public std::string `[`state`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1af5e1628163d884b79bb303156c07b1fd) | 
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1aba82d97ec94e80249fe144adbbf1701f) | 

## Members

#### `public boost::optional< std::string > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1aa898ff5deb31a2b7b343780e3393c236) 

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a37f3ee00183a38fa99fb33ef062b08e3) 

#### `public int `[`task_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a6b4df2984c6a3e3f06510b108010b23b) 

#### `public boost::optional< int > `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a7a0f548c0b3382e1a60ffb801a8705e9) 

#### `public boost::optional< int > `[`parent_id`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1a2c97e616457bbdc9e0e9e7636d5ce4dc) 

#### `public int `[`priority`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1abe704dde6febb302953cbbd5db1abcbe) 

#### `public std::string `[`state`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1af5e1628163d884b79bb303156c07b1fd) 

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1ada__task__info_1aba82d97ec94e80249fe144adbbf1701f) 

# struct `metal::gdb::mi2::address_location` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::string > `[`expression`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a1a148f76ea85e6e239eed8eb184d5a89) | 
`public boost::optional< std::uint64_t > `[`funcaddr`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a0741d485d5c5ef5f3752df59a6465085) | 
`public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1ac8b265f15a02bf5d321a9e207212829f) | 
`public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1af8571759eb9b1fa1713c2d8fa899f601)`() = default` | 
`public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a9ee606c33db03fdf2eb9d97ca3bcdc2e)`(const address_location &) = default` | 
`public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a416e505858746552392b06db797b7173)`(address_location &&) = default` | 
`public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a7190fe98217c27841ca329842bb0e573)`(const std::string & expression)` | 
`public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1ae06ddbfe53848e451e3e8e22a4fe98c5)`(std::uint64_t funcaddr)` | 
`public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a38906d4e0c9dac1a5ea3428f44edcb31)`(const std::string & filename,std::uint64_t funcaddr)` | 

## Members

#### `public boost::optional< std::string > `[`expression`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a1a148f76ea85e6e239eed8eb184d5a89) 

#### `public boost::optional< std::uint64_t > `[`funcaddr`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a0741d485d5c5ef5f3752df59a6465085) 

#### `public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1ac8b265f15a02bf5d321a9e207212829f) 

#### `public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1af8571759eb9b1fa1713c2d8fa899f601)`() = default` 

#### `public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a9ee606c33db03fdf2eb9d97ca3bcdc2e)`(const address_location &) = default` 

#### `public  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a416e505858746552392b06db797b7173)`(address_location &&) = default` 

#### `public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a7190fe98217c27841ca329842bb0e573)`(const std::string & expression)` 

#### `public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1ae06ddbfe53848e451e3e8e22a4fe98c5)`(std::uint64_t funcaddr)` 

#### `public inline  `[`address_location`](#structmetal_1_1gdb_1_1mi2_1_1address__location_1a38906d4e0c9dac1a5ea3428f44edcb31)`(const std::string & filename,std::uint64_t funcaddr)` 

# struct `metal::gdb::mi2::arg` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1arg_1a0a880b8b30c0c2d9f0db9911534d0816) | 
`public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1arg_1a4817498ebe936aa12749aeb5648ebe48) | 
`public boost::optional< std::string > `[`type`](#structmetal_1_1gdb_1_1mi2_1_1arg_1ac4cfcb63c4103ed65e7d57b54067d485) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1arg_1a0a880b8b30c0c2d9f0db9911534d0816) 

#### `public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1arg_1a4817498ebe936aa12749aeb5648ebe48) 

#### `public boost::optional< std::string > `[`type`](#structmetal_1_1gdb_1_1mi2_1_1arg_1ac4cfcb63c4103ed65e7d57b54067d485) 

# struct `metal::gdb::mi2::async_output` 

Class representing asynchronous output.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public enum `[`metal::gdb::mi2::async_output::type_t`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a572fca628951febe603ad4d41105adff)` `[`type`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1aa6567beaea709c0f75c01cee542b6e35) | 
`public std::string `[`class_`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a72fbb9e6d0258013f228a2cf0341c0c7) | Currently only "stopped", but kept for further extensions.
`public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`results`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a948d2934496fba780d91a403bf15641a) | The actual data of the output.
`enum `[`type_t`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a572fca628951febe603ad4d41105adff) | The type of asynchronous output.

## Members

#### `public enum `[`metal::gdb::mi2::async_output::type_t`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a572fca628951febe603ad4d41105adff)` `[`type`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1aa6567beaea709c0f75c01cee542b6e35) 

#### `public std::string `[`class_`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a72fbb9e6d0258013f228a2cf0341c0c7) 

Currently only "stopped", but kept for further extensions.

#### `public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`results`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a948d2934496fba780d91a403bf15641a) 

The actual data of the output.

#### `enum `[`type_t`](#structmetal_1_1gdb_1_1mi2_1_1async__output_1a572fca628951febe603ad4d41105adff) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
exec            | 
status            | 
notify            | 

The type of asynchronous output.

# struct `metal::gdb::mi2::async_result` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`reason`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a86ef84d6e380126ae51082dc28bf6168) | 
`public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`content`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1ada41149f3e0e3dde9238fbfdd44a2c7c) | 
`public template<>`  <br/>`inline T `[`as`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a8ab8d6db1abf3cfce9e41053cdbfecee)`() const` | 
`public inline const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`find`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a75375cfbffa87fe8e7693dc53d918fd4)`(const char * key)` | 
`public inline boost::optional< const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & > `[`find_if`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a49e0fe55d1e8f6a207d8ef4b41aa7d20)`(const char * key)` | 

## Members

#### `public std::string `[`reason`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a86ef84d6e380126ae51082dc28bf6168) 

#### `public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`content`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1ada41149f3e0e3dde9238fbfdd44a2c7c) 

#### `public template<>`  <br/>`inline T `[`as`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a8ab8d6db1abf3cfce9e41053cdbfecee)`() const` 

#### `public inline const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`find`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a75375cfbffa87fe8e7693dc53d918fd4)`(const char * key)` 

#### `public inline boost::optional< const `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & > `[`find_if`](#structmetal_1_1gdb_1_1mi2_1_1async__result_1a49e0fe55d1e8f6a207d8ef4b41aa7d20)`(const char * key)` 

# struct `metal::gdb::mi2::breakpoint` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6addb367fa434804247e7b121758f859) | 
`public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ad8d08556d0e5849ea236eeaf55cd02e0) | 
`public boost::optional< std::string > `[`catch_type`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4c56a0548d0992884560c4419887d154) | 
`public std::string `[`disp`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6243924c111c9a8928107b503c5074de) | 
`public bool `[`enabled`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a1d6024d71e801343d91433083b16debb) | 
`public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a71a67c3ac2fa69499b4d22c271db5c78) | 
`public boost::optional< std::string > `[`func`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8dda98017bb9e8be28cb2c6f1c0ae8a9) | 
`public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6711bcd7c37f97c7bdfd84e3eec5fde4) | 
`public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1af2dee708bdebd8ce8550e4f9dc771567) | 
`public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ad9cb7d4f72e57df80914ceae6387131d) | 
`public boost::optional< std::vector< std::string > > `[`thread_groups`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1af6ffd66e6841f902bb9fa45590c2be37) | 
`public boost::optional< std::string > `[`at`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a96ff807cedc535a7973ea22a8160b627) | 
`public boost::optional< std::string > `[`pending`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8c274fc3091e1b005f1fd78c7d15e5a2) | 
`public boost::optional< std::string > `[`evaluated_by`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a734952c01a64e41c953bf99bf989a5ed) | 
`public boost::optional< std::string > `[`thread`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1aafca6eb378cd26a6df07bcb95cec4a95) | 
`public boost::optional< std::string > `[`task`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4e4717996da86fd2fcb2beb65a75a7ba) | 
`public boost::optional< std::string > `[`cond`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4bf7b7476162ec6457c2b8c1d52c419b) | 
`public boost::optional< int > `[`ignore`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a730ee4dc3a628d8812b36d842d0bedd2) | 
`public boost::optional< int > `[`enable`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ab7cb586f162371afb613636706e2affc) | 
`public boost::optional< std::string > `[`traceframe_usage`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a5ca3183227a0eb9b213be5b47ba223a3) | 
`public boost::optional< std::string > `[`static_tracepoint_marker_string_id`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a9ccfba608cef3ab205524a7c26a3c715) | 
`public boost::optional< std::string > `[`mask`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a537670974a38fa717f2f289f8dc25386) | 
`public boost::optional< int > `[`pass`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a0be2fb070a74a65b5ea732b02ecfa00f) | 
`public boost::optional< std::string > `[`original_location`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1aa2c227ad3053203853d538feee41c017) | 
`public int `[`times`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a556105e0280ce641280ef590aaf1091f) | 
`public boost::optional< bool > `[`installed`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a367f1c45cac15f1e5c7e9bc633c486d8) | 
`public boost::optional< std::string > `[`what`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8a58245cb4527a4f1387814b07505513) | 

## Members

#### `public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6addb367fa434804247e7b121758f859) 

#### `public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ad8d08556d0e5849ea236eeaf55cd02e0) 

#### `public boost::optional< std::string > `[`catch_type`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4c56a0548d0992884560c4419887d154) 

#### `public std::string `[`disp`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6243924c111c9a8928107b503c5074de) 

#### `public bool `[`enabled`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a1d6024d71e801343d91433083b16debb) 

#### `public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a71a67c3ac2fa69499b4d22c271db5c78) 

#### `public boost::optional< std::string > `[`func`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8dda98017bb9e8be28cb2c6f1c0ae8a9) 

#### `public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a6711bcd7c37f97c7bdfd84e3eec5fde4) 

#### `public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1af2dee708bdebd8ce8550e4f9dc771567) 

#### `public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ad9cb7d4f72e57df80914ceae6387131d) 

#### `public boost::optional< std::vector< std::string > > `[`thread_groups`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1af6ffd66e6841f902bb9fa45590c2be37) 

#### `public boost::optional< std::string > `[`at`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a96ff807cedc535a7973ea22a8160b627) 

#### `public boost::optional< std::string > `[`pending`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8c274fc3091e1b005f1fd78c7d15e5a2) 

#### `public boost::optional< std::string > `[`evaluated_by`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a734952c01a64e41c953bf99bf989a5ed) 

#### `public boost::optional< std::string > `[`thread`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1aafca6eb378cd26a6df07bcb95cec4a95) 

#### `public boost::optional< std::string > `[`task`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4e4717996da86fd2fcb2beb65a75a7ba) 

#### `public boost::optional< std::string > `[`cond`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a4bf7b7476162ec6457c2b8c1d52c419b) 

#### `public boost::optional< int > `[`ignore`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a730ee4dc3a628d8812b36d842d0bedd2) 

#### `public boost::optional< int > `[`enable`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1ab7cb586f162371afb613636706e2affc) 

#### `public boost::optional< std::string > `[`traceframe_usage`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a5ca3183227a0eb9b213be5b47ba223a3) 

#### `public boost::optional< std::string > `[`static_tracepoint_marker_string_id`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a9ccfba608cef3ab205524a7c26a3c715) 

#### `public boost::optional< std::string > `[`mask`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a537670974a38fa717f2f289f8dc25386) 

#### `public boost::optional< int > `[`pass`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a0be2fb070a74a65b5ea732b02ecfa00f) 

#### `public boost::optional< std::string > `[`original_location`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1aa2c227ad3053203853d538feee41c017) 

#### `public int `[`times`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a556105e0280ce641280ef590aaf1091f) 

#### `public boost::optional< bool > `[`installed`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a367f1c45cac15f1e5c7e9bc633c486d8) 

#### `public boost::optional< std::string > `[`what`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint_1a8a58245cb4527a4f1387814b07505513) 

# struct `metal::gdb::mi2::breakpoint_created` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public breakpoint `[`bkpt`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__created_1a707691216bf643f863c8c28504e30331) | 

## Members

#### `public breakpoint `[`bkpt`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__created_1a707691216bf643f863c8c28504e30331) 

# struct `metal::gdb::mi2::breakpoint_deleted` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__deleted_1a9c3e310dac584ab27624a0b622a5fdcd) | 

## Members

#### `public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__deleted_1a9c3e310dac584ab27624a0b622a5fdcd) 

# struct `metal::gdb::mi2::breakpoint_modified` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public breakpoint `[`bkpt`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__modified_1a03b22483ef5f6d30c45616b476174a2c) | 

## Members

#### `public breakpoint `[`bkpt`](#structmetal_1_1gdb_1_1mi2_1_1breakpoint__modified_1a03b22483ef5f6d30c45616b476174a2c) 

# struct `metal::gdb::mi2::cmd_param_changed` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`param`](#structmetal_1_1gdb_1_1mi2_1_1cmd__param__changed_1a25e76f65f6ef79ee1e01d871dc3b16af) | 
`public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1cmd__param__changed_1add1fad3ad5c5eb7e59f7664dc5040d5f) | 

## Members

#### `public std::string `[`param`](#structmetal_1_1gdb_1_1mi2_1_1cmd__param__changed_1a25e76f65f6ef79ee1e01d871dc3b16af) 

#### `public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1cmd__param__changed_1add1fad3ad5c5eb7e59f7664dc5040d5f) 

# struct `metal::gdb::mi2::connection_notification` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1aa2a368286cf46cfcc9efa478babc0f4c) | 
`public std::string `[`func`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1a83ece8bed59b6736bc1270b7a2982f90) | 
`public std::vector< std::string > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1a385581de623b21f68e61eb315825084c) | 

## Members

#### `public std::string `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1aa2a368286cf46cfcc9efa478babc0f4c) 

#### `public std::string `[`func`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1a83ece8bed59b6736bc1270b7a2982f90) 

#### `public std::vector< std::string > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1connection__notification_1a385581de623b21f68e61eb315825084c) 

# struct `metal::gdb::mi2::download_info` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a479f20f849be99b50d0e41a77d1eb04c) | 
`public std::size_t `[`load_size`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a9f5c3dd9215ed0b4a901e7e7eb987083) | 
`public std::size_t `[`transfer_rate`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a8b264a9fac59babe605403cfd1c5b660) | 
`public std::size_t `[`write_rate`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1ab0ad92d4c3e656823935373971b06ce4) | 

## Members

#### `public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a479f20f849be99b50d0e41a77d1eb04c) 

#### `public std::size_t `[`load_size`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a9f5c3dd9215ed0b4a901e7e7eb987083) 

#### `public std::size_t `[`transfer_rate`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1a8b264a9fac59babe605403cfd1c5b660) 

#### `public std::size_t `[`write_rate`](#structmetal_1_1gdb_1_1mi2_1_1download__info_1ab0ad92d4c3e656823935373971b06ce4) 

# struct `metal::gdb::mi2::download_status` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`section`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a7162d0b5454583826b30618e9086a3c9) | 
`public boost::optional< std::size_t > `[`section_sent`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1ae0625f77729ba3c1710a1911dc9af3ec) | 
`public boost::optional< std::size_t > `[`total_sent`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1af041cc6d53c3072d6b4c61400088c988) | 
`public std::size_t `[`section_size`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a0e17ac539c21f9ad4e4323a1ba488964) | 
`public std::size_t `[`total_size`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a398c22c6fc27c9eb659243906b59306c) | 

## Members

#### `public std::string `[`section`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a7162d0b5454583826b30618e9086a3c9) 

#### `public boost::optional< std::size_t > `[`section_sent`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1ae0625f77729ba3c1710a1911dc9af3ec) 

#### `public boost::optional< std::size_t > `[`total_sent`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1af041cc6d53c3072d6b4c61400088c988) 

#### `public std::size_t `[`section_size`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a0e17ac539c21f9ad4e4323a1ba488964) 

#### `public std::size_t `[`total_size`](#structmetal_1_1gdb_1_1mi2_1_1download__status_1a398c22c6fc27c9eb659243906b59306c) 

# struct `metal::gdb::mi2::error_` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`msg`](#structmetal_1_1gdb_1_1mi2_1_1error___1a26c38c1d3a0c3a0f0071b1d5c188453a) | 
`public boost::optional< std::string > `[`code`](#structmetal_1_1gdb_1_1mi2_1_1error___1acb141683fe42101613691fa645625521) | 

## Members

#### `public std::string `[`msg`](#structmetal_1_1gdb_1_1mi2_1_1error___1a26c38c1d3a0c3a0f0071b1d5c188453a) 

#### `public boost::optional< std::string > `[`code`](#structmetal_1_1gdb_1_1mi2_1_1error___1acb141683fe42101613691fa645625521) 

# struct `metal::gdb::mi2::exception` 

```
struct metal::gdb::mi2::exception
  : public metal::gdb::mi2::interpreter_error
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public error_ `[`err`](#structmetal_1_1gdb_1_1mi2_1_1exception_1a9f8e151820deaf8d18bfe5f1fa95249a) | 
`public inline  `[`exception`](#structmetal_1_1gdb_1_1mi2_1_1exception_1a2d1e228ce0d3b6836879f1c1186b8a9a)`(const error_ & err)` | 

## Members

#### `public error_ `[`err`](#structmetal_1_1gdb_1_1mi2_1_1exception_1a9f8e151820deaf8d18bfe5f1fa95249a) 

#### `public inline  `[`exception`](#structmetal_1_1gdb_1_1mi2_1_1exception_1a2d1e228ce0d3b6836879f1c1186b8a9a)`(const error_ & err)` 

# struct `metal::gdb::mi2::explicit_location` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::string > `[`source`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a40fff83c171417a8a1e22259cd7114d5) | 
`public boost::optional< std::string > `[`function`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1aef33332632e195921bad0c16141dff61) | 
`public boost::optional< std::string > `[`label`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a03d6035cf9d6d0df1bcd434e05475b3c) | 
`public boost::optional< std::size_t > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1ae31ef3d26997b6ac421658f052a8c744) | 
`public boost::optional< int > `[`line_offset`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a87b58f305c7a22b39b88c2ed23589d4c) | 

## Members

#### `public boost::optional< std::string > `[`source`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a40fff83c171417a8a1e22259cd7114d5) 

#### `public boost::optional< std::string > `[`function`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1aef33332632e195921bad0c16141dff61) 

#### `public boost::optional< std::string > `[`label`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a03d6035cf9d6d0df1bcd434e05475b3c) 

#### `public boost::optional< std::size_t > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1ae31ef3d26997b6ac421658f052a8c744) 

#### `public boost::optional< int > `[`line_offset`](#structmetal_1_1gdb_1_1mi2_1_1explicit__location_1a87b58f305c7a22b39b88c2ed23589d4c) 

# struct `metal::gdb::mi2::found_tracepoint` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`traceframe`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1a30eba6491076dbd2421400a10fe3e56b) | 
`public int `[`tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1ad175e1dff1dff50b9086760f5c1aac50) | 
`public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1a07e5d110099ef35c27381f1e8c8b13a7) | 

## Members

#### `public int `[`traceframe`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1a30eba6491076dbd2421400a10fe3e56b) 

#### `public int `[`tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1ad175e1dff1dff50b9086760f5c1aac50) 

#### `public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1found__tracepoint_1a07e5d110099ef35c27381f1e8c8b13a7) 

# struct `metal::gdb::mi2::frame` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`level`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a6f072df94ddb14a9d0f75eae3c630c1a) | 
`public boost::optional< std::string > `[`func`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a7157575c737d9bad2c9b6b19822e8df8) | 
`public boost::optional< std::uint64_t > `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a9dff90ae76f9e34a964c6db72fb216df) | 
`public boost::optional< std::string > `[`file`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a972dbd30e52ea881a9bf1bb6f4a621dc) | 
`public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1frame_1ab050c75e47edbdd5437d9fa8649a7c09) | 
`public boost::optional< std::string > `[`from`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a7d6c87dcf6b6b142b6004b9906fbc1ad) | 
`public boost::optional< std::vector< arg > > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a07bd503dceda2ca01714bb585d732634) | 

## Members

#### `public int `[`level`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a6f072df94ddb14a9d0f75eae3c630c1a) 

#### `public boost::optional< std::string > `[`func`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a7157575c737d9bad2c9b6b19822e8df8) 

#### `public boost::optional< std::uint64_t > `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a9dff90ae76f9e34a964c6db72fb216df) 

#### `public boost::optional< std::string > `[`file`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a972dbd30e52ea881a9bf1bb6f4a621dc) 

#### `public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1frame_1ab050c75e47edbdd5437d9fa8649a7c09) 

#### `public boost::optional< std::string > `[`from`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a7d6c87dcf6b6b142b6004b9906fbc1ad) 

#### `public boost::optional< std::vector< arg > > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1frame_1a07bd503dceda2ca01714bb585d732634) 

# struct `metal::gdb::mi2::frame_impl` 

```
struct metal::gdb::mi2::frame_impl
  : public metal::debug::frame
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public process & `[`proc`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a9458da73a1dba43f18a00bfcdb08fe3c) | 
`public metal::gdb::mi2::interpreter & `[`_interpreter`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a25056acb3d7220ce8e3d72b5c89486f4) | 
`public std::ostream & `[`_log`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1af6acd7ae9d11be8bcfd6d783ea925325) | 
`public std::unordered_map< std::string, std::uint64_t > `[`regs`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a1d14b7637a4f05a0ab4103b33699452d)`()` | 
`public void `[`set`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1aa4d0e151025302c5c52d127c2f44f67a)`(const std::string & var,const std::string & val)` | 
`public void `[`set`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1ac5a1fb351ed77557f4ae655db627097d)`(const std::string & var,std::size_t idx,const std::string & val)` | 
`public boost::optional< `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` > `[`call`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1af36125909a920413913c66a4f8634308)`(const std::string & cl)` | 
`public `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` `[`print`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1abf22c5cb8f19c53cbf6f3a98505c267c)`(const std::string & pt,bool bitwise)` | 
`public void `[`return_`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a277094e76a3dd23a74ab3bcd96a9cf85)`(const std::string & value)` | 
`public inline  `[`frame_impl`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a214a3fa635431f00089cb9e2b41ebb53)`(std::string && id,std::vector< `[`metal::debug::arg`](#structmetal_1_1debug_1_1arg)` > && args,process & proc,mi2::interpreter & interpreter,std::ostream & log_)` | 
`public void `[`set_exit`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a09b8a323e3b739a18ea9eb97b4c4a99e)`(int code)` | 
`public void `[`select`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a2777b7b6ac439632340f47c16c8fb3b9)`(int frame)` | 
`public virtual std::vector< `[`metal::debug::backtrace_elem`](#structmetal_1_1debug_1_1backtrace__elem)` > `[`backtrace`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a7a85064161636d64607d228e54248474)`()` | 
`public std::size_t `[`get_size`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a737ecaf67e5c67fd47762cfd4f9aa453)`(const std::string pt)` | 
`public boost::optional< `[`metal::debug::address_info`](#structmetal_1_1debug_1_1address__info)` > `[`addr2line`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a764c68366f4fde5b7d073a76f997ff1a)`(std::uint64_t addr) const` | 
`public void `[`disable`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a13058095f0ef07b7d8dbf248d9973fcf)`(const `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` | 
`public void `[`enable`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a62100a11c47a1b5472e2a186345ba139)`(const `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` | 
`public std::vector< std::uint8_t > `[`read_memory`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a63f55a41c76727b53ebc5df7ac1c2461)`(std::uint64_t addr,std::size_t size)` | 
`public void `[`write_memory`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a9b4ca77c18838c5df612ad037cc070ee)`(std::uint64_t addr,const std::vector< std::uint8_t > & vec)` | 
`public inline std::ostream & `[`log`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a2d4fc661830e142a93d6452b5945b3df)`()` | 
`public inline metal::debug::interpreter & `[`interpreter`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1ac4c03a1cd5865144af42f2800ce2da68)`()` | 

## Members

#### `public process & `[`proc`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a9458da73a1dba43f18a00bfcdb08fe3c) 

#### `public metal::gdb::mi2::interpreter & `[`_interpreter`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a25056acb3d7220ce8e3d72b5c89486f4) 

#### `public std::ostream & `[`_log`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1af6acd7ae9d11be8bcfd6d783ea925325) 

#### `public std::unordered_map< std::string, std::uint64_t > `[`regs`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a1d14b7637a4f05a0ab4103b33699452d)`()` 

#### `public void `[`set`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1aa4d0e151025302c5c52d127c2f44f67a)`(const std::string & var,const std::string & val)` 

#### `public void `[`set`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1ac5a1fb351ed77557f4ae655db627097d)`(const std::string & var,std::size_t idx,const std::string & val)` 

#### `public boost::optional< `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` > `[`call`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1af36125909a920413913c66a4f8634308)`(const std::string & cl)` 

#### `public `[`metal::debug::var`](#structmetal_1_1debug_1_1var)` `[`print`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1abf22c5cb8f19c53cbf6f3a98505c267c)`(const std::string & pt,bool bitwise)` 

#### `public void `[`return_`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a277094e76a3dd23a74ab3bcd96a9cf85)`(const std::string & value)` 

#### `public inline  `[`frame_impl`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a214a3fa635431f00089cb9e2b41ebb53)`(std::string && id,std::vector< `[`metal::debug::arg`](#structmetal_1_1debug_1_1arg)` > && args,process & proc,mi2::interpreter & interpreter,std::ostream & log_)` 

#### `public void `[`set_exit`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a09b8a323e3b739a18ea9eb97b4c4a99e)`(int code)` 

#### `public void `[`select`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a2777b7b6ac439632340f47c16c8fb3b9)`(int frame)` 

#### `public virtual std::vector< `[`metal::debug::backtrace_elem`](#structmetal_1_1debug_1_1backtrace__elem)` > `[`backtrace`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a7a85064161636d64607d228e54248474)`()` 

#### `public std::size_t `[`get_size`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a737ecaf67e5c67fd47762cfd4f9aa453)`(const std::string pt)` 

#### `public boost::optional< `[`metal::debug::address_info`](#structmetal_1_1debug_1_1address__info)` > `[`addr2line`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a764c68366f4fde5b7d073a76f997ff1a)`(std::uint64_t addr) const` 

#### `public void `[`disable`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a13058095f0ef07b7d8dbf248d9973fcf)`(const `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` 

#### `public void `[`enable`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a62100a11c47a1b5472e2a186345ba139)`(const `[`metal::debug::break_point`](#classmetal_1_1debug_1_1break__point)` & bp)` 

#### `public std::vector< std::uint8_t > `[`read_memory`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a63f55a41c76727b53ebc5df7ac1c2461)`(std::uint64_t addr,std::size_t size)` 

#### `public void `[`write_memory`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a9b4ca77c18838c5df612ad037cc070ee)`(std::uint64_t addr,const std::vector< std::uint8_t > & vec)` 

#### `public inline std::ostream & `[`log`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1a2d4fc661830e142a93d6452b5945b3df)`()` 

#### `public inline metal::debug::interpreter & `[`interpreter`](#structmetal_1_1gdb_1_1mi2_1_1frame__impl_1ac4c03a1cd5865144af42f2800ce2da68)`()` 

# struct `metal::gdb::mi2::groups` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a4193d834d574cb739aadde9302f648f1) | 
`public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a841758a741f11f314e5437d615fb763a) | 
`public boost::optional< int > `[`pid`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a58ca7622725000245fe80b0a39b8c290) | 
`public boost::optional< int > `[`exit_code`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a4d305feecec5323195a04d26b59cc1d8) | 
`public boost::optional< int > `[`num_children`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a7785ed67cb9f8462070613b6ed392b5a) | 
`public boost::optional< std::vector< thread > > `[`threads`](#structmetal_1_1gdb_1_1mi2_1_1groups_1ad83624d3b97c115bb3244bee165f4c24) | 
`public boost::optional< std::vector< int > > `[`cores`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a3861bb089ebc3dd9a11f4eed6236e720) | 
`public boost::optional< std::string > `[`executable`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a14c05464b807eac060729a753ed0f020) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a4193d834d574cb739aadde9302f648f1) 

#### `public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a841758a741f11f314e5437d615fb763a) 

#### `public boost::optional< int > `[`pid`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a58ca7622725000245fe80b0a39b8c290) 

#### `public boost::optional< int > `[`exit_code`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a4d305feecec5323195a04d26b59cc1d8) 

#### `public boost::optional< int > `[`num_children`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a7785ed67cb9f8462070613b6ed392b5a) 

#### `public boost::optional< std::vector< thread > > `[`threads`](#structmetal_1_1gdb_1_1mi2_1_1groups_1ad83624d3b97c115bb3244bee165f4c24) 

#### `public boost::optional< std::vector< int > > `[`cores`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a3861bb089ebc3dd9a11f4eed6236e720) 

#### `public boost::optional< std::string > `[`executable`](#structmetal_1_1gdb_1_1mi2_1_1groups_1a14c05464b807eac060729a753ed0f020) 

# struct `metal::gdb::mi2::info_ada_exception` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1info__ada__exception_1a396d7b645d404efc24110deffd3e7633) | 
`public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1info__ada__exception_1af4497a8c6f2590daf88b487715abff7e) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1info__ada__exception_1a396d7b645d404efc24110deffd3e7633) 

#### `public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1info__ada__exception_1af4497a8c6f2590daf88b487715abff7e) 

# struct `metal::gdb::mi2::interpreter_error` 

```
struct metal::gdb::mi2::interpreter_error
  : public metal::debug::interpreter_error
```  

Exception for an error occuring in the gdb interpreter.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::is_vector` 

```
struct metal::gdb::mi2::is_vector
  : public false_type
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::is_vector< std::vector< T > >` 

```
struct metal::gdb::mi2::is_vector< std::vector< T > >
  : public true_type
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::library_loaded` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1ae8cef2fd09c9486b7444ed248b45a7d2) | 
`public std::string `[`target_name`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1af73b70e38cc812c76d2d5ff9dcfa0ea1) | 
`public std::string `[`host_name`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1ab6d90533b708a186d8127baf442bad99) | 
`public boost::optional< std::string > `[`symbols_loaded`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1abc7b20ae08ba608ba4993e1cdba5edce) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1ae8cef2fd09c9486b7444ed248b45a7d2) 

#### `public std::string `[`target_name`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1af73b70e38cc812c76d2d5ff9dcfa0ea1) 

#### `public std::string `[`host_name`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1ab6d90533b708a186d8127baf442bad99) 

#### `public boost::optional< std::string > `[`symbols_loaded`](#structmetal_1_1gdb_1_1mi2_1_1library__loaded_1abc7b20ae08ba608ba4993e1cdba5edce) 

# struct `metal::gdb::mi2::library_unloaded` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a49db3ec131045d428fefbdaa4f9d4201) | 
`public std::string `[`target_name`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a050113601058269781c5e947c474e150) | 
`public std::string `[`host_name`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a1cdae2802d332e4128550a10f6bf378b) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a49db3ec131045d428fefbdaa4f9d4201) 

#### `public std::string `[`target_name`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a050113601058269781c5e947c474e150) 

#### `public std::string `[`host_name`](#structmetal_1_1gdb_1_1mi2_1_1library__unloaded_1a1cdae2802d332e4128550a10f6bf378b) 

# struct `metal::gdb::mi2::line_asm_insn` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1afcdf4d81822e86379d1e676f03cd8415) | 
`public std::string `[`func_name`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a4178fa7856e3971e6d89de0cbda1ef47) | 
`public std::size_t `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a00fb969debc8da77f98fc417b2883aaa) | 
`public std::string `[`inst`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a4ab7e8f3cc272c781f7746fff4ee0a22) | 
`public boost::optional< std::string > `[`opcodes`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a88f6fbb045df8dea9540ac5905459d3b) | 

## Members

#### `public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1afcdf4d81822e86379d1e676f03cd8415) 

#### `public std::string `[`func_name`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a4178fa7856e3971e6d89de0cbda1ef47) 

#### `public std::size_t `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a00fb969debc8da77f98fc417b2883aaa) 

#### `public std::string `[`inst`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a4ab7e8f3cc272c781f7746fff4ee0a22) 

#### `public boost::optional< std::string > `[`opcodes`](#structmetal_1_1gdb_1_1mi2_1_1line__asm__insn_1a88f6fbb045df8dea9540ac5905459d3b) 

# struct `metal::gdb::mi2::linespec_location` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::size_t > `[`linenum`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aa804c638fe2cbb90e10e8a978350f5e6) | 
`public boost::optional< int > `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1abcc71959f8497506fa35eef9400f5ef7) | 
`public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aca35944bc4960fc0118261055514f744) | 
`public boost::optional< std::string > `[`function`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a2878f54ce9a38e622b49a3923706bacb) | 
`public boost::optional< std::string > `[`label`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1ab4b488bbe5db4e961a60efb3cd6a8da9) | 
`public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aa2305581328aed05d9ec3bb298c1249b)`() = default` | 
`public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a90d1578b58eedd8ee2f8bd650a728428)`(const linespec_location &) = default` | 
`public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a81b6d0ad9f0b333f687e6ccaaf84012f)`(linespec_location &&) = default` | 
`public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a83af0ee98f423be7084141e20da6b4c9)`(std::size_t linenum)` | 
`public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a241824e6fed42afa5bf42e681f35a5d8)`(const std::string & filename,std::size_t linenum)` | 
`public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a81e4a317ef606a3896e5d7fe893bad3f)`(const std::string & function)` | 

## Members

#### `public boost::optional< std::size_t > `[`linenum`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aa804c638fe2cbb90e10e8a978350f5e6) 

#### `public boost::optional< int > `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1abcc71959f8497506fa35eef9400f5ef7) 

#### `public boost::optional< std::string > `[`filename`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aca35944bc4960fc0118261055514f744) 

#### `public boost::optional< std::string > `[`function`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a2878f54ce9a38e622b49a3923706bacb) 

#### `public boost::optional< std::string > `[`label`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1ab4b488bbe5db4e961a60efb3cd6a8da9) 

#### `public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1aa2305581328aed05d9ec3bb298c1249b)`() = default` 

#### `public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a90d1578b58eedd8ee2f8bd650a728428)`(const linespec_location &) = default` 

#### `public  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a81b6d0ad9f0b333f687e6ccaaf84012f)`(linespec_location &&) = default` 

#### `public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a83af0ee98f423be7084141e20da6b4c9)`(std::size_t linenum)` 

#### `public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a241824e6fed42afa5bf42e681f35a5d8)`(const std::string & filename,std::size_t linenum)` 

#### `public inline  `[`linespec_location`](#structmetal_1_1gdb_1_1mi2_1_1linespec__location_1a81e4a317ef606a3896e5d7fe893bad3f)`(const std::string & function)` 

# struct `metal::gdb::mi2::list` 

```
struct metal::gdb::mi2::list
  : public boost::variant< std::vector< value >, std::vector< result > >
```  

A list, i.e. a sequence of values or results.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline const std::vector< `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` > & `[`as_values`](#structmetal_1_1gdb_1_1mi2_1_1list_1a589947e5f329175307c157d188feaff2)`() const` | Try to interpret it as a sequence of values. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is a sequence of results instead.
`public inline const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & `[`as_results`](#structmetal_1_1gdb_1_1mi2_1_1list_1abafc95e6ad2cb5ed3cb2c5148d823f03)`() const` | Try to interpret it as a sequence of results. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is a sequence of values instead.
`typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1list_1a7333adf716e29d1af4d6a7a2561d328c) | 

## Members

#### `public inline const std::vector< `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` > & `[`as_values`](#structmetal_1_1gdb_1_1mi2_1_1list_1a589947e5f329175307c157d188feaff2)`() const` 

Try to interpret it as a sequence of values. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is a sequence of results instead.

#### `public inline const std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > & `[`as_results`](#structmetal_1_1gdb_1_1mi2_1_1list_1abafc95e6ad2cb5ed3cb2c5148d823f03)`() const` 

Try to interpret it as a sequence of results. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is a sequence of values instead.

#### `typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1list_1a7333adf716e29d1af4d6a7a2561d328c) 

# struct `metal::gdb::mi2::list_t` 

```
struct metal::gdb::mi2::list_t
  : public boost::static_visitor< std::string >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<>`  <br/>`inline std::string `[`operator()`](#structmetal_1_1gdb_1_1mi2_1_1list__t_1adfcc03db6c8d521e86d06c7fb594c574)`(const T & tup) const` | 

## Members

#### `public template<>`  <br/>`inline std::string `[`operator()`](#structmetal_1_1gdb_1_1mi2_1_1list__t_1adfcc03db6c8d521e86d06c7fb594c574)`(const T & tup) const` 

# struct `metal::gdb::mi2::memory_changed` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a3de30dbe57f52724dbfdf6ed01eff52e) | 
`public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1afbb0bf8071f4cf476a0a33dd02a61ddc) | 
`public int `[`len`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a49789b46bfc92323e0f754b6b8bdae7c) | 
`public boost::optional< std::string > `[`code`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a94ea4c8e4f3d48ec1b7566dac4fedb45) | 

## Members

#### `public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a3de30dbe57f52724dbfdf6ed01eff52e) 

#### `public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1afbb0bf8071f4cf476a0a33dd02a61ddc) 

#### `public int `[`len`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a49789b46bfc92323e0f754b6b8bdae7c) 

#### `public boost::optional< std::string > `[`code`](#structmetal_1_1gdb_1_1mi2_1_1memory__changed_1a94ea4c8e4f3d48ec1b7566dac4fedb45) 

# struct `metal::gdb::mi2::memory_entry` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1aef9233564eba97f7a9318b0d410a4259) | 
`public std::vector< std::uint8_t > `[`data`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1a67a8d1e832dc61e1eaf41c4dd94da377) | 
`public boost::optional< std::string > `[`ascii`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1a23794fda0bd030d9096b59147bef7e4c) | 

## Members

#### `public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1aef9233564eba97f7a9318b0d410a4259) 

#### `public std::vector< std::uint8_t > `[`data`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1a67a8d1e832dc61e1eaf41c4dd94da377) 

#### `public boost::optional< std::string > `[`ascii`](#structmetal_1_1gdb_1_1mi2_1_1memory__entry_1a23794fda0bd030d9096b59147bef7e4c) 

# struct `metal::gdb::mi2::memory_region` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1a1292c456af6d3806e0183da86d41d4b8) | 
`public std::size_t `[`length`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1aaf1aeb68511248aaf3012e8121f58bf8) | 
`public boost::optional< std::vector< std::uint8_t > > `[`contents`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1a7a2facc79efd76879f75cf756dd98943) | 

## Members

#### `public std::uint64_t `[`address`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1a1292c456af6d3806e0183da86d41d4b8) 

#### `public std::size_t `[`length`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1aaf1aeb68511248aaf3012e8121f58bf8) 

#### `public boost::optional< std::vector< std::uint8_t > > `[`contents`](#structmetal_1_1gdb_1_1mi2_1_1memory__region_1a7a2facc79efd76879f75cf756dd98943) 

# struct `metal::gdb::mi2::mismatched_token` 

```
struct metal::gdb::mi2::mismatched_token
  : public metal::gdb::mi2::unexpected_record
```  

Thrown if a synchronous operation has another token then expected.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`mismatched_token`](#structmetal_1_1gdb_1_1mi2_1_1mismatched__token_1ab7e23db5bd654e8a867e74fbdf152f5d)`(std::uint64_t expected,std::uint64_t got)` | 

## Members

#### `public inline  `[`mismatched_token`](#structmetal_1_1gdb_1_1mi2_1_1mismatched__token_1ab7e23db5bd654e8a867e74fbdf152f5d)`(std::uint64_t expected,std::uint64_t got)` 

# struct `metal::gdb::mi2::missing_value` 

```
struct metal::gdb::mi2::missing_value
  : public metal::gdb::mi2::interpreter_error
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`value_name`](#structmetal_1_1gdb_1_1mi2_1_1missing__value_1a9bf1d920198a7d3dec9768d9d811c141) | 
`public inline  `[`missing_value`](#structmetal_1_1gdb_1_1mi2_1_1missing__value_1a1c8e326b8d7b9d9baedb23918cce49a0)`(const std::string & value_name)` | 

## Members

#### `public std::string `[`value_name`](#structmetal_1_1gdb_1_1mi2_1_1missing__value_1a9bf1d920198a7d3dec9768d9d811c141) 

#### `public inline  `[`missing_value`](#structmetal_1_1gdb_1_1mi2_1_1missing__value_1a1c8e326b8d7b9d9baedb23918cce49a0)`(const std::string & value_name)` 

# struct `metal::gdb::mi2::os_info` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< std::string > `[`header`](#structmetal_1_1gdb_1_1mi2_1_1os__info_1acf60d30f1a770567bb18c97ea051facc) | 
`public std::vector< std::vector< std::string > > `[`values`](#structmetal_1_1gdb_1_1mi2_1_1os__info_1a9e290a320a827fd0dd0551c549fea6c9) | 

## Members

#### `public std::vector< std::string > `[`header`](#structmetal_1_1gdb_1_1mi2_1_1os__info_1acf60d30f1a770567bb18c97ea051facc) 

#### `public std::vector< std::vector< std::string > > `[`values`](#structmetal_1_1gdb_1_1mi2_1_1os__info_1a9e290a320a827fd0dd0551c549fea6c9) 

# struct `metal::gdb::mi2::parser_error` 

```
struct metal::gdb::mi2::parser_error
  : public metal::gdb::mi2::interpreter_error
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::read_memory` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a554f1723dcbacee3d75a7707b267838f) | 
`public std::size_t `[`nr_bytes`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1aa5d8e59a4231f5ba769f5537d4073537) | 
`public std::size_t `[`total_bytes`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a7e8b6e29330e3f91bf4edb489ac6a0c0) | 
`public std::uint64_t `[`next_row`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a28caeaeb51a7b87152102b4503945488) | 
`public std::uint64_t `[`prev_row`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1abf0a3e47d8883e87bc3020b76b65392e) | 
`public std::uint64_t `[`next_page`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a3d235f3bfd83abe980378a74559b594d) | 
`public std::uint64_t `[`prev_page`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a1ffeb26c7e283ec50edc7d7d0e89171e) | 
`public std::vector< memory_entry > `[`memory`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a7df8dbf4f624fc23ad154642c4ba85a5) | 

## Members

#### `public std::uint64_t `[`addr`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a554f1723dcbacee3d75a7707b267838f) 

#### `public std::size_t `[`nr_bytes`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1aa5d8e59a4231f5ba769f5537d4073537) 

#### `public std::size_t `[`total_bytes`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a7e8b6e29330e3f91bf4edb489ac6a0c0) 

#### `public std::uint64_t `[`next_row`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a28caeaeb51a7b87152102b4503945488) 

#### `public std::uint64_t `[`prev_row`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1abf0a3e47d8883e87bc3020b76b65392e) 

#### `public std::uint64_t `[`next_page`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a3d235f3bfd83abe980378a74559b594d) 

#### `public std::uint64_t `[`prev_page`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a1ffeb26c7e283ec50edc7d7d0e89171e) 

#### `public std::vector< memory_entry > `[`memory`](#structmetal_1_1gdb_1_1mi2_1_1read__memory_1a7df8dbf4f624fc23ad154642c4ba85a5) 

# struct `metal::gdb::mi2::read_memory_bytes` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`begin`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a75fd468ef9fda399de651cad60015b7c) | 
`public std::uint64_t `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a7e2eac53d54943d158021a674b82579f) | 
`public std::uint64_t `[`end`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a753c5e801e42bf8f3be4ca12d629d592) | 
`public std::vector< std::uint8_t > `[`contents`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a7a1f8f44aaec7ab50a8bc0216d9f06cf) | 

## Members

#### `public std::uint64_t `[`begin`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a75fd468ef9fda399de651cad60015b7c) 

#### `public std::uint64_t `[`offset`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a7e2eac53d54943d158021a674b82579f) 

#### `public std::uint64_t `[`end`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a753c5e801e42bf8f3be4ca12d629d592) 

#### `public std::vector< std::uint8_t > `[`contents`](#structmetal_1_1gdb_1_1mi2_1_1read__memory__bytes_1a7a1f8f44aaec7ab50a8bc0216d9f06cf) 

# struct `metal::gdb::mi2::record_started` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1afa0bea29932ef206b925485a112fd845) | 
`public std::string `[`method`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1ab8ca2c3aecea8bb74b2041a6da5e2203) | 
`public boost::optional< std::string > `[`format`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1aca90c2578391aa2a6f7d6ad0fa4ac360) | 

## Members

#### `public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1afa0bea29932ef206b925485a112fd845) 

#### `public std::string `[`method`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1ab8ca2c3aecea8bb74b2041a6da5e2203) 

#### `public boost::optional< std::string > `[`format`](#structmetal_1_1gdb_1_1mi2_1_1record__started_1aca90c2578391aa2a6f7d6ad0fa4ac360) 

# struct `metal::gdb::mi2::record_stopped` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1record__stopped_1afce6ce8eda0c64c57df64a179fb52d1d) | 

## Members

#### `public int `[`thread_group`](#structmetal_1_1gdb_1_1mi2_1_1record__stopped_1afce6ce8eda0c64c57df64a179fb52d1d) 

# struct `metal::gdb::mi2::register_value` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::size_t `[`number`](#structmetal_1_1gdb_1_1mi2_1_1register__value_1a87018fbc61670ba8190d6fd2013da542) | 
`public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1register__value_1ab0d92bef3c91db456c47f5efbce26f18) | 

## Members

#### `public std::size_t `[`number`](#structmetal_1_1gdb_1_1mi2_1_1register__value_1a87018fbc61670ba8190d6fd2013da542) 

#### `public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1register__value_1ab0d92bef3c91db456c47f5efbce26f18) 

# struct `metal::gdb::mi2::result` 

A value with a key.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`variable`](#structmetal_1_1gdb_1_1mi2_1_1result_1a7abfd3e3804d5e9b1f82455335b6c6e8) | 
`public std::unique_ptr< `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` > `[`value_p`](#structmetal_1_1gdb_1_1mi2_1_1result_1ae6a7ac5bebefd1a1474f461b26fa9119) | 
`public `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`value_`](#structmetal_1_1gdb_1_1mi2_1_1result_1a7813abd072c5a5c50b7b153575a05818) | 
`public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1a09fcc83ae4e385e4372ca4bfb37d17ed)`() = default` | 
`public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1a2711d6dd941901f4683b01a06ce7b4b9)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &)` | 
`public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1aa31632d01e27e3cd200de38e57120b4c)`(`[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &&) = default` | 
`public `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1result_1a92d5ea51f5078855f33ed3f6128e256b)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &)` | 
`public `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1result_1a29e3a31063a7e21805b03f3d05d890a1)`(`[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &&) = default` | 

## Members

#### `public std::string `[`variable`](#structmetal_1_1gdb_1_1mi2_1_1result_1a7abfd3e3804d5e9b1f82455335b6c6e8) 

#### `public std::unique_ptr< `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` > `[`value_p`](#structmetal_1_1gdb_1_1mi2_1_1result_1ae6a7ac5bebefd1a1474f461b26fa9119) 

#### `public `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`value_`](#structmetal_1_1gdb_1_1mi2_1_1result_1a7813abd072c5a5c50b7b153575a05818) 

#### `public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1a09fcc83ae4e385e4372ca4bfb37d17ed)`() = default` 

#### `public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1a2711d6dd941901f4683b01a06ce7b4b9)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &)` 

#### `public  `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result_1aa31632d01e27e3cd200de38e57120b4c)`(`[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &&) = default` 

#### `public `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1result_1a92d5ea51f5078855f33ed3f6128e256b)`(const `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &)` 

#### `public `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1result_1a29e3a31063a7e21805b03f3d05d890a1)`(`[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` &&) = default` 

# struct `metal::gdb::mi2::result_output` 

The output of a synchronous operation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`class_`](#structmetal_1_1gdb_1_1mi2_1_1result__output_1a27d06c5c896588ad94c146512f5fc082) | The class of the output.
`public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`results`](#structmetal_1_1gdb_1_1mi2_1_1result__output_1aa53121a237f0e056ed0a1362573bba34) | The results of it.

## Members

#### `public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`class_`](#structmetal_1_1gdb_1_1mi2_1_1result__output_1a27d06c5c896588ad94c146512f5fc082) 

The class of the output.

#### `public std::vector< `[`result`](#structmetal_1_1gdb_1_1mi2_1_1result)` > `[`results`](#structmetal_1_1gdb_1_1mi2_1_1result__output_1aa53121a237f0e056ed0a1362573bba34) 

The results of it.

# struct `metal::gdb::mi2::running` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1running_1a0554160fdf8e5eac1371204d5929080f) | 

## Members

#### `public std::string `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1running_1a0554160fdf8e5eac1371204d5929080f) 

# struct `metal::gdb::mi2::source_info` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1a649c47cf577d4fca633d968d7015e1ec) | 
`public std::string `[`file`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1aecc809fb7580bd13f55b26cbaffb7a38) | 
`public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1a00f50a8e8ad6d13096754f5857290cf0) | 
`public boost::optional< std::string > `[`macro_info`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1ae90837554530f6159b80d840be00cf50) | 

## Members

#### `public boost::optional< int > `[`line`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1a649c47cf577d4fca633d968d7015e1ec) 

#### `public std::string `[`file`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1aecc809fb7580bd13f55b26cbaffb7a38) 

#### `public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1a00f50a8e8ad6d13096754f5857290cf0) 

#### `public boost::optional< std::string > `[`macro_info`](#structmetal_1_1gdb_1_1mi2_1_1source__info_1ae90837554530f6159b80d840be00cf50) 

# struct `metal::gdb::mi2::src_and_asm_line` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`line`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1aebcc420db3bd17e15dbb504099bd5f66) | 
`public std::string `[`file`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1aa2a1284bdb5d2504b50bc490fc9b09cb) | 
`public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1ac0fe67b95fba37007e20740f198e199e) | 
`public boost::optional< std::vector< struct line_asm_insn > > `[`line_asm_insn`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1a7ea3e5f29992c09fde47f5cb732f9a1c) | 

## Members

#### `public int `[`line`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1aebcc420db3bd17e15dbb504099bd5f66) 

#### `public std::string `[`file`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1aa2a1284bdb5d2504b50bc490fc9b09cb) 

#### `public boost::optional< std::string > `[`fullname`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1ac0fe67b95fba37007e20740f198e199e) 

#### `public boost::optional< std::vector< struct line_asm_insn > > `[`line_asm_insn`](#structmetal_1_1gdb_1_1mi2_1_1src__and__asm__line_1a7ea3e5f29992c09fde47f5cb732f9a1c) 

# struct `metal::gdb::mi2::stopped` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public enum metal::gdb::mi2::stopped::reason_t `[`reason`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1a93958d9af2dbfbfa8faf74d22c2ddecd) | 
`public std::string `[`stopped_`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1af8aa6825564958b9355a9bd4e48ee865) | 
`public std::string `[`core`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1acff75fa92fe9895c18eb277c4e7793ea) | 
`enum `[`reason_t`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1ab89e4f626745d7a227649c76e9b0beed) | 

## Members

#### `public enum metal::gdb::mi2::stopped::reason_t `[`reason`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1a93958d9af2dbfbfa8faf74d22c2ddecd) 

#### `public std::string `[`stopped_`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1af8aa6825564958b9355a9bd4e48ee865) 

#### `public std::string `[`core`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1acff75fa92fe9895c18eb277c4e7793ea) 

#### `enum `[`reason_t`](#structmetal_1_1gdb_1_1mi2_1_1stopped_1ab89e4f626745d7a227649c76e9b0beed) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
breakpoint_hit            | A breakpoint was reached.
watchpoint_trigger            | A watchpoint was triggered.
read_watchpoint_trigger            | A read watchpoint was triggered.
access_watchpoint_trigger            | An access watchpoint was triggered.
function_finished            | An _exec_finish or similar CLI command was accomplished.
location_reached            | An _exec_until or similar CLI command was accomplished.
watchpoint_scope            | A watchpoint has gone out of scope.
end_stepping_range            | An _exec_next, _exec_next_instruction, _exec_step, _exec_step_instruction or similar CLI command was accomplished.
exited_signalled            | The inferior exited because of a signal.
exited            | The inferior exited.
exited_normally            | The inferior exited normally.
signal_received            | A signal was received by the inferior.
solib_event            | The inferior has stopped due to a library being loaded or unloaded. This can happen when stop_on_solib_events (see Files) is set or when a catch load or catch unload catchpoint is in use (see Set Catchpoints).
fork            | The inferior has forked. This is reported when catch fork (see Set Catchpoints) has been used.
vfork            | The inferior has vforked. This is reported in when catch vfork (see Set Catchpoints) has been used.
syscall_entry            | The inferior entered a system call. This is reported when catch syscall (see Set Catchpoints) has been used.
syscall_return            | The inferior returned from a system call. This is reported when catch syscall (see Set Catchpoints) has been used.
exec            | The inferior called exec. This is reported when catch exec (see Set Catchpoints) has been used.

# struct `metal::gdb::mi2::stream_record` 

A stream record as given used by the mi2 interface.

GDB internally maintains a number of output streams: the console, the target, and the log. The output intended for each of these streams is funneled through the GDB/MI interface using stream records.

Each stream record begins with a unique prefix character which identifies its stream (see GDB/MI Output Syntax). In addition to the prefix, each stream record contains a string-output. This is either raw text (with an implicit new line) or a quoted C string (which does not contain an implicit newline).

consoleThe console output stream contains text that should be displayed in the CLI console window. It contains the textual responses to CLI commands.

targetThe target output stream contains any textual output from the running target. This is only present when GDB�s event loop is truly asynchronous, which is currently only the case for remote targets.

logThe log stream contains debugging messages being produced by GDB�s internals.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public enum `[`metal::gdb::mi2::stream_record::type_t`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a0c9485d5825dd24186b006bbba1c9bba)` `[`type`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1af54066a97e6fd9e6db86307c8bc22665) | 
`public std::string `[`content`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a21ce54a2c5ecfa4fadca23f39775998f) | 
`enum `[`type_t`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a0c9485d5825dd24186b006bbba1c9bba) | The type of the stream record.

## Members

#### `public enum `[`metal::gdb::mi2::stream_record::type_t`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a0c9485d5825dd24186b006bbba1c9bba)` `[`type`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1af54066a97e6fd9e6db86307c8bc22665) 

#### `public std::string `[`content`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a21ce54a2c5ecfa4fadca23f39775998f) 

#### `enum `[`type_t`](#structmetal_1_1gdb_1_1mi2_1_1stream__record_1a0c9485d5825dd24186b006bbba1c9bba) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
console            | 
target            | 
log            | 

The type of the stream record.

# struct `metal::gdb::mi2::symbol_line` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::uint64_t `[`pc`](#structmetal_1_1gdb_1_1mi2_1_1symbol__line_1a5cbd5fba44a5c9c2f870592d828e6995) | 
`public std::string `[`line`](#structmetal_1_1gdb_1_1mi2_1_1symbol__line_1a23863eccc544dcf2b0041639dfc0dcf7) | 

## Members

#### `public std::uint64_t `[`pc`](#structmetal_1_1gdb_1_1mi2_1_1symbol__line_1a5cbd5fba44a5c9c2f870592d828e6995) 

#### `public std::string `[`line`](#structmetal_1_1gdb_1_1mi2_1_1symbol__line_1a23863eccc544dcf2b0041639dfc0dcf7) 

# struct `metal::gdb::mi2::tag` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::thread` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread_1a501297251de696d67b3cc05a525e3f7c) | 
`public std::string `[`target_id`](#structmetal_1_1gdb_1_1mi2_1_1thread_1ad6ed567a011c1549bf2f3b938a16c9d2) | 
`public std::vector< frame > `[`frames`](#structmetal_1_1gdb_1_1mi2_1_1thread_1a99e3b3c177f013448466b2329a863a2c) | 
`public std::string `[`state`](#structmetal_1_1gdb_1_1mi2_1_1thread_1ad6c0772f3ee8fc8838c7107816531119) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread_1a501297251de696d67b3cc05a525e3f7c) 

#### `public std::string `[`target_id`](#structmetal_1_1gdb_1_1mi2_1_1thread_1ad6ed567a011c1549bf2f3b938a16c9d2) 

#### `public std::vector< frame > `[`frames`](#structmetal_1_1gdb_1_1mi2_1_1thread_1a99e3b3c177f013448466b2329a863a2c) 

#### `public std::string `[`state`](#structmetal_1_1gdb_1_1mi2_1_1thread_1ad6c0772f3ee8fc8838c7107816531119) 

# struct `metal::gdb::mi2::thread_created` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__created_1a7927b1f95e8be79a4a06cdf4993af6bb) | 
`public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__created_1a14b5aa99546372fc489c4c2f1ad24722) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__created_1a7927b1f95e8be79a4a06cdf4993af6bb) 

#### `public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__created_1a14b5aa99546372fc489c4c2f1ad24722) 

# struct `metal::gdb::mi2::thread_exited` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__exited_1abb32e4fc17ee8fe0e120361a2ad7813b) | 
`public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__exited_1a6ca64c83485fa48e4a9f086aaf24f7fa) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__exited_1abb32e4fc17ee8fe0e120361a2ad7813b) 

#### `public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__exited_1a6ca64c83485fa48e4a9f086aaf24f7fa) 

# struct `metal::gdb::mi2::thread_group_added` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__added_1a2923379c29c784a84aeb9bb9f3cba5a7) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__added_1a2923379c29c784a84aeb9bb9f3cba5a7) 

# struct `metal::gdb::mi2::thread_group_exited` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__exited_1acf545006df12a58ea617cd0eb7cb9164) | 
`public boost::optional< int > `[`exited`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__exited_1ac0ba9b33b3196d079e649bba588625eb) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__exited_1acf545006df12a58ea617cd0eb7cb9164) 

#### `public boost::optional< int > `[`exited`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__exited_1ac0ba9b33b3196d079e649bba588625eb) 

# struct `metal::gdb::mi2::thread_group_removed` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__removed_1a7312b87211899c7182e20b4378e4cc5b) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__removed_1a7312b87211899c7182e20b4378e4cc5b) 

# struct `metal::gdb::mi2::thread_group_started` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__started_1a9b578a3f16d37f4918b308af2dca9233) | 
`public int `[`pid`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__started_1a8c85b304616f7f71742f5e4d5316a162) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__started_1a9b578a3f16d37f4918b308af2dca9233) 

#### `public int `[`pid`](#structmetal_1_1gdb_1_1mi2_1_1thread__group__started_1a8c85b304616f7f71742f5e4d5316a162) 

# struct `metal::gdb::mi2::thread_id_list` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< int > `[`thread_ids`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1aa158160dec43f508b4bdd8bb258aae88) | 
`public int `[`current_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1ad837e51a72f2ca721d13e8ecf4847f37) | 
`public int `[`number_of_threads`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1a40b003e4145871e221c5f3a6b80921a2) | 

## Members

#### `public std::vector< int > `[`thread_ids`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1aa158160dec43f508b4bdd8bb258aae88) 

#### `public int `[`current_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1ad837e51a72f2ca721d13e8ecf4847f37) 

#### `public int `[`number_of_threads`](#structmetal_1_1gdb_1_1mi2_1_1thread__id__list_1a40b003e4145871e221c5f3a6b80921a2) 

# struct `metal::gdb::mi2::thread_info` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1aef7dc391d1efc0a2e7cd53094ad8fb58) | 
`public std::string `[`target_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a344607ead2a3de23f60b086e4f67b857) | 
`public boost::optional< std::string > `[`details`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a4f1f41a9b13b771ea67931bdff497dd1) | 
`public enum metal::gdb::mi2::thread_info::state_t `[`state`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1aa7f9dd00354e0ff7f64f65518fbcf456) | 
`public boost::optional< int > `[`core`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a630181bde5152a79c0f36326bdd4628d) | 
`public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a4aec38fb484cfff9a95cb6a52ef4c5de) | 
`enum `[`state_t`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1ae838ac8be78742ea01834e5f0bb802f2) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1aef7dc391d1efc0a2e7cd53094ad8fb58) 

#### `public std::string `[`target_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a344607ead2a3de23f60b086e4f67b857) 

#### `public boost::optional< std::string > `[`details`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a4f1f41a9b13b771ea67931bdff497dd1) 

#### `public enum metal::gdb::mi2::thread_info::state_t `[`state`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1aa7f9dd00354e0ff7f64f65518fbcf456) 

#### `public boost::optional< int > `[`core`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a630181bde5152a79c0f36326bdd4628d) 

#### `public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1a4aec38fb484cfff9a95cb6a52ef4c5de) 

#### `enum `[`state_t`](#structmetal_1_1gdb_1_1mi2_1_1thread__info_1ae838ac8be78742ea01834e5f0bb802f2) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
stopped            | 
running            | 

# struct `metal::gdb::mi2::thread_select` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a8caa85f1430258001911053ca3375dbe) | 
`public int `[`new_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a14b49c999f0307b1b71ec6b3eca113a3) | 
`public std::vector< arg > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a99aac0271abe8249f97ee11f641158d8) | 

## Members

#### `public boost::optional< struct frame > `[`frame`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a8caa85f1430258001911053ca3375dbe) 

#### `public int `[`new_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a14b49c999f0307b1b71ec6b3eca113a3) 

#### `public std::vector< arg > `[`args`](#structmetal_1_1gdb_1_1mi2_1_1thread__select_1a99aac0271abe8249f97ee11f641158d8) 

# struct `metal::gdb::mi2::thread_selected` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__selected_1a86394432042f10277ac35344d0aa42e4) | 
`public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__selected_1a51a4014297fd8a79766c22712f0c0be8) | 

## Members

#### `public int `[`id`](#structmetal_1_1gdb_1_1mi2_1_1thread__selected_1a86394432042f10277ac35344d0aa42e4) 

#### `public int `[`gid`](#structmetal_1_1gdb_1_1mi2_1_1thread__selected_1a51a4014297fd8a79766c22712f0c0be8) 

# struct `metal::gdb::mi2::thread_state` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< thread_info > `[`threads`](#structmetal_1_1gdb_1_1mi2_1_1thread__state_1a9f2eaac0e34a13afe7a3907814571b22) | 
`public int `[`current_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__state_1acbecbc6089353efb234c4af93f0315b5) | 

## Members

#### `public std::vector< thread_info > `[`threads`](#structmetal_1_1gdb_1_1mi2_1_1thread__state_1a9f2eaac0e34a13afe7a3907814571b22) 

#### `public int `[`current_thread_id`](#structmetal_1_1gdb_1_1mi2_1_1thread__state_1acbecbc6089353efb234c4af93f0315b5) 

# struct `metal::gdb::mi2::trace_status` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`supported`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aad25fd90aa7192c64da483956292f830) | 
`public bool `[`running`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a008f316a556d2e79cec3374010b5a11d) | 
`public boost::optional< std::string > `[`stop_reason`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae1b8c82b7bf9470d8b836cb3e48653b9) | 
`public boost::optional< int > `[`stopping_tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ad7bd644e9ec9beeffa50d36c838294d7) | 
`public boost::optional< std::size_t > `[`frames`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae12154135b6e1f9e67e0437529e21494) | 
`public boost::optional< std::size_t > `[`frames_created`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aed8d6e29525490eca12095ebb0d68a7f) | 
`public boost::optional< std::size_t > `[`buffer_size`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aa6f252eef58394add86877fe90c0bc44) | 
`public boost::optional< std::size_t > `[`buffer_free`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae371e630b757574aae156f4b1ceaf3c1) | 
`public bool `[`circular`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a067efbd378647ca43d759801c37fe3e0) | 
`public bool `[`disconnected`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a4358708b35074bc56d90b526fc1f0dc9) | 
`public boost::optional< std::string > `[`trace_file`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aa6b6f0fa0434ef7e8751927ec5259d25) | 

## Members

#### `public bool `[`supported`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aad25fd90aa7192c64da483956292f830) 

#### `public bool `[`running`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a008f316a556d2e79cec3374010b5a11d) 

#### `public boost::optional< std::string > `[`stop_reason`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae1b8c82b7bf9470d8b836cb3e48653b9) 

#### `public boost::optional< int > `[`stopping_tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ad7bd644e9ec9beeffa50d36c838294d7) 

#### `public boost::optional< std::size_t > `[`frames`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae12154135b6e1f9e67e0437529e21494) 

#### `public boost::optional< std::size_t > `[`frames_created`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aed8d6e29525490eca12095ebb0d68a7f) 

#### `public boost::optional< std::size_t > `[`buffer_size`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aa6f252eef58394add86877fe90c0bc44) 

#### `public boost::optional< std::size_t > `[`buffer_free`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1ae371e630b757574aae156f4b1ceaf3c1) 

#### `public bool `[`circular`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a067efbd378647ca43d759801c37fe3e0) 

#### `public bool `[`disconnected`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1a4358708b35074bc56d90b526fc1f0dc9) 

#### `public boost::optional< std::string > `[`trace_file`](#structmetal_1_1gdb_1_1mi2_1_1trace__status_1aa6b6f0fa0434ef7e8751927ec5259d25) 

# struct `metal::gdb::mi2::trace_variable` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1aa23f0ea66b04ce227104badc8830a9e3) | 
`public std::int64_t `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1af002b4a4ac39f0223d76c93a7b908db5) | 
`public boost::optional< std::int64_t > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1adb76aa27957abd6e584a8f8609d25252) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1aa23f0ea66b04ce227104badc8830a9e3) 

#### `public std::int64_t `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1af002b4a4ac39f0223d76c93a7b908db5) 

#### `public boost::optional< std::int64_t > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1trace__variable_1adb76aa27957abd6e584a8f8609d25252) 

# struct `metal::gdb::mi2::traceframe_changed` 

```
struct metal::gdb::mi2::traceframe_changed
  : public boost::variant< traceframe_changed_t, traceframe_changed_end >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed_1a66a3e5e2cd2d0dab449e49f11832de72) | 

## Members

#### `typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed_1a66a3e5e2cd2d0dab449e49f11832de72) 

# struct `metal::gdb::mi2::traceframe_changed_end` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::blank `[`end`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__end_1accf958f897be1bf72b1bfb4670155227) | 

## Members

#### `public boost::blank `[`end`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__end_1accf958f897be1bf72b1bfb4670155227) 

# struct `metal::gdb::mi2::traceframe_changed_t` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`num`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__t_1aa5b84511c9b2da10828606fb188ca609) | 
`public std::string `[`tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__t_1aef749f6bdf1ca9460cf00dc32a81aa88) | 

## Members

#### `public int `[`num`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__t_1aa5b84511c9b2da10828606fb188ca609) 

#### `public std::string `[`tracepoint`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__changed__t_1aef749f6bdf1ca9460cf00dc32a81aa88) 

# struct `metal::gdb::mi2::traceframe_collection` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::vector< register_value > `[`explicit_variables`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a06613d0a88d38bb84ddd8a66b17476c0) | 
`public std::vector< register_value > `[`computed_expressions`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a71af06c63b8052f24cabdc2977f73e24) | 
`public std::vector< register_value > `[`registers`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1adb4c6287333420fa212d80b549b0907c) | 
`public std::vector< register_value > `[`tvars`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a6c4d588a0470c6932a3a46c5df3d0903) | 
`public std::vector< memory_region > `[`memory`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a675fbdb35f0b5546b4b0f82f1302fa13) | 

## Members

#### `public std::vector< register_value > `[`explicit_variables`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a06613d0a88d38bb84ddd8a66b17476c0) 

#### `public std::vector< register_value > `[`computed_expressions`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a71af06c63b8052f24cabdc2977f73e24) 

#### `public std::vector< register_value > `[`registers`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1adb4c6287333420fa212d80b549b0907c) 

#### `public std::vector< register_value > `[`tvars`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a6c4d588a0470c6932a3a46c5df3d0903) 

#### `public std::vector< memory_region > `[`memory`](#structmetal_1_1gdb_1_1mi2_1_1traceframe__collection_1a675fbdb35f0b5546b4b0f82f1302fa13) 

# struct `metal::gdb::mi2::tsv_frame` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public boost::optional< std::string > `[`name`](#structmetal_1_1gdb_1_1mi2_1_1tsv__frame_1af2d2de5167b15d324d52ad724db42f08) | 
`public boost::optional< std::string > `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1tsv__frame_1aa180ccc6d7ac11b0862f3f012931394c) | 

## Members

#### `public boost::optional< std::string > `[`name`](#structmetal_1_1gdb_1_1mi2_1_1tsv__frame_1af2d2de5167b15d324d52ad724db42f08) 

#### `public boost::optional< std::string > `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1tsv__frame_1aa180ccc6d7ac11b0862f3f012931394c) 

# struct `metal::gdb::mi2::tsv_modified` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1a5915cb98bd821bc490cdf923780818f0) | 
`public std::string `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1ab7a7b26d808137d33a14c2dcdfe3e94d) | 
`public boost::optional< std::string > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1a8bb0a09a6efe4bc13ba89ae8338716c3) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1a5915cb98bd821bc490cdf923780818f0) 

#### `public std::string `[`initial`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1ab7a7b26d808137d33a14c2dcdfe3e94d) 

#### `public boost::optional< std::string > `[`current`](#structmetal_1_1gdb_1_1mi2_1_1tsv__modified_1a8bb0a09a6efe4bc13ba89ae8338716c3) 

# struct `metal::gdb::mi2::tuple` 

```
struct metal::gdb::mi2::tuple
  : public std::vector< result >
```  

A tuple, i.e. a sequence of results.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1tuple_1abedc2db494eab0a7f42a697b508131e2) | 

## Members

#### `typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1tuple_1abedc2db494eab0a7f42a697b508131e2) 

# struct `metal::gdb::mi2::unexpected_async_record` 

```
struct metal::gdb::mi2::unexpected_async_record
  : public metal::gdb::mi2::unexpected_record
```  

Thrown if a async record with token that was not expected is yielded.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`unexpected_async_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__async__record_1ae998bfc9fd879b9a42d6f9a82baa8b49)`(std::uint64_t token,const std::string & line)` | 

## Members

#### `public inline  `[`unexpected_async_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__async__record_1ae998bfc9fd879b9a42d6f9a82baa8b49)`(std::uint64_t token,const std::string & line)` 

# struct `metal::gdb::mi2::unexpected_record` 

```
struct metal::gdb::mi2::unexpected_record
  : public metal::gdb::mi2::interpreter_error
```  

Is thrown if the record the interpreter yields is another than expected.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`unexpected_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__record_1aab0939a5beaf8b82c004092ab7912a16)`(const std::string & line)` | 

## Members

#### `public inline  `[`unexpected_record`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__record_1aab0939a5beaf8b82c004092ab7912a16)`(const std::string & line)` 

# struct `metal::gdb::mi2::unexpected_result_class` 

```
struct metal::gdb::mi2::unexpected_result_class
  : public metal::gdb::mi2::interpreter_error
```  

Thrown if the wrong result class is yielded by the operation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`expected`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1a1b702b3005448c8b4c89166484ac346d) | 
`public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`got`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1ae324a727de34839168055579e056aa81) | 
`public std::string `[`msg`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1aff873bf84a5dab522cd858880a52c16b) | 
`public inline  `[`unexpected_result_class`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1aad07eaa4e3c795d0cf5c4c8c071a3d86)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` ex,`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` got)` | 
`public inline  `[`unexpected_result_class`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1a2a83c51b7de05ec18af4076c40895784)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` ex,`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` got,const std::string & msg)` | 

## Members

#### `public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`expected`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1a1b702b3005448c8b4c89166484ac346d) 

#### `public `[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` `[`got`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1ae324a727de34839168055579e056aa81) 

#### `public std::string `[`msg`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1aff873bf84a5dab522cd858880a52c16b) 

#### `public inline  `[`unexpected_result_class`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1aad07eaa4e3c795d0cf5c4c8c071a3d86)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` ex,`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` got)` 

#### `public inline  `[`unexpected_result_class`](#structmetal_1_1gdb_1_1mi2_1_1unexpected__result__class_1a2a83c51b7de05ec18af4076c40895784)`(`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` ex,`[`result_class`](#output_8hpp_1a01bb39d061f72b2c3b4861db9adadb68)` got,const std::string & msg)` 

# struct `metal::gdb::mi2::unexpected_type` 

```
struct metal::gdb::mi2::unexpected_type
  : public metal::gdb::mi2::interpreter_error
```  

Thrown if the interpreter attempts to interpret the value as another type than given.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::value` 

```
struct metal::gdb::mi2::value
  : public boost::variant< std::string, tuple, boost::recursive_wrapper< list > >
```  

A value, i.e. either a string, a tuple or a list.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value_1aaab689dc36ecd1e9eba6b36caa3968de)`()` | 
`public template<>`  <br/>`inline  `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value_1af54b1dc5cbcefe97d57f876b3096bd0d)`(T && str)` | 
`public template<>`  <br/>[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1value_1a8aafbd78f4bdf7f1e10001612e352445)`(T && rhs)` | 
`public inline const std::string & `[`as_string`](#structmetal_1_1gdb_1_1mi2_1_1value_1a90824c6c977ea428f82ccf08595fb66c)`() const` | Try to interpret it as a string. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is not a string.
`public inline const `[`list`](#structmetal_1_1gdb_1_1mi2_1_1list)` & `[`as_list`](#structmetal_1_1gdb_1_1mi2_1_1value_1a764f8968b7b0b49446f257afed9e0e2d)`() const` | Try to interpret it as a list. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is not a list.
`public inline const `[`tuple`](#structmetal_1_1gdb_1_1mi2_1_1tuple)` & `[`as_tuple`](#structmetal_1_1gdb_1_1mi2_1_1value_1ac24666cf93391b08ef0ecf97ec62b40a)`() const` | Try to interpret it as a tuple. May throw unexpected_tuple if it is not a tuple.
`typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1value_1a249b41fc583ed61ba2b25a230c87820d) | 

## Members

#### `public inline  `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value_1aaab689dc36ecd1e9eba6b36caa3968de)`()` 

#### `public template<>`  <br/>`inline  `[`value`](#structmetal_1_1gdb_1_1mi2_1_1value_1af54b1dc5cbcefe97d57f876b3096bd0d)`(T && str)` 

#### `public template<>`  <br/>[`value`](#structmetal_1_1gdb_1_1mi2_1_1value)` & `[`operator=`](#structmetal_1_1gdb_1_1mi2_1_1value_1a8aafbd78f4bdf7f1e10001612e352445)`(T && rhs)` 

#### `public inline const std::string & `[`as_string`](#structmetal_1_1gdb_1_1mi2_1_1value_1a90824c6c977ea428f82ccf08595fb66c)`() const` 

Try to interpret it as a string. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is not a string.

#### `public inline const `[`list`](#structmetal_1_1gdb_1_1mi2_1_1list)` & `[`as_list`](#structmetal_1_1gdb_1_1mi2_1_1value_1a764f8968b7b0b49446f257afed9e0e2d)`() const` 

Try to interpret it as a list. May throw [unexpected_type](#structmetal_1_1gdb_1_1mi2_1_1unexpected__type) if it is not a list.

#### `public inline const `[`tuple`](#structmetal_1_1gdb_1_1mi2_1_1tuple)` & `[`as_tuple`](#structmetal_1_1gdb_1_1mi2_1_1value_1ac24666cf93391b08ef0ecf97ec62b40a)`() const` 

Try to interpret it as a tuple. May throw unexpected_tuple if it is not a tuple.

#### `typedef `[`father_type`](#structmetal_1_1gdb_1_1mi2_1_1value_1a249b41fc583ed61ba2b25a230c87820d) 

# struct `metal::gdb::mi2::varobj` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a2d0fd02acf04e02899fcacf46d76069c) | 
`public int `[`numchild`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a22b91d0a4e141d471668d33dd5498687) | 
`public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a8fce7d806c69ffe86a3ef4c500cb0550) | 
`public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1aaf61fc7821dbba7e3ecf867adf343f24) | 
`public boost::optional< int > `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1ab41107abfbb35afd72e6c0c31f9a1cd2) | 
`public bool `[`has_more`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1acd2d493e6868e9a6803163e81b3d01ca) | 
`public bool `[`dynamic`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1ab7276617b6c295ed2a1d20f09eb8d46f) | 
`public boost::optional< std::string > `[`displayhint`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a3206368ec3010309d657071c77db683a) | 
`public boost::optional< std::string > `[`exp`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a9d44cefe663eea613984457098271b35) | 
`public bool `[`frozen`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a0b7f33d01dde5007cf6bc3122793316a) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a2d0fd02acf04e02899fcacf46d76069c) 

#### `public int `[`numchild`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a22b91d0a4e141d471668d33dd5498687) 

#### `public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a8fce7d806c69ffe86a3ef4c500cb0550) 

#### `public std::string `[`type`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1aaf61fc7821dbba7e3ecf867adf343f24) 

#### `public boost::optional< int > `[`thread_id`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1ab41107abfbb35afd72e6c0c31f9a1cd2) 

#### `public bool `[`has_more`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1acd2d493e6868e9a6803163e81b3d01ca) 

#### `public bool `[`dynamic`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1ab7276617b6c295ed2a1d20f09eb8d46f) 

#### `public boost::optional< std::string > `[`displayhint`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a3206368ec3010309d657071c77db683a) 

#### `public boost::optional< std::string > `[`exp`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a9d44cefe663eea613984457098271b35) 

#### `public bool `[`frozen`](#structmetal_1_1gdb_1_1mi2_1_1varobj_1a0b7f33d01dde5007cf6bc3122793316a) 

# struct `metal::gdb::mi2::varobj_update` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1acb1646af026f2b9d23ce1b6c49ac2ab0) | 
`public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a4b13ba930ac4f4e9e4a3d71660622cad) | 
`public boost::optional< bool > `[`in_scope`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1adff07077e2f9ce95f30dbc3625c59f9a) | 
`public boost::optional< bool > `[`type_changed`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a918a0c209e298ce0b43c6de2c518d26d) | 
`public boost::optional< std::string > `[`new_type`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a87bd9316bad715bd3b464e0324b75547) | 
`public boost::optional< int > `[`new_num_children`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a1f8c0b3f43b3882346f0032fb8d0f7b0) | 
`public boost::optional< std::string > `[`displayhint`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1ad0fb104632bffdac9a9f7a662c0474d9) | 
`public bool `[`has_more`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a37d9567aba7d1752b76f12b2a0e11cef) | 
`public bool `[`dynamic`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a53de712ef640817759cbe14f6e6c209e) | 
`public std::vector< std::string > `[`new_children`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a2fb11e9d8aabe12f86d9b04ecaa74e4b) | 

## Members

#### `public std::string `[`name`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1acb1646af026f2b9d23ce1b6c49ac2ab0) 

#### `public std::string `[`value`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a4b13ba930ac4f4e9e4a3d71660622cad) 

#### `public boost::optional< bool > `[`in_scope`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1adff07077e2f9ce95f30dbc3625c59f9a) 

#### `public boost::optional< bool > `[`type_changed`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a918a0c209e298ce0b43c6de2c518d26d) 

#### `public boost::optional< std::string > `[`new_type`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a87bd9316bad715bd3b464e0324b75547) 

#### `public boost::optional< int > `[`new_num_children`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a1f8c0b3f43b3882346f0032fb8d0f7b0) 

#### `public boost::optional< std::string > `[`displayhint`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1ad0fb104632bffdac9a9f7a662c0474d9) 

#### `public bool `[`has_more`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a37d9567aba7d1752b76f12b2a0e11cef) 

#### `public bool `[`dynamic`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a53de712ef640817759cbe14f6e6c209e) 

#### `public std::vector< std::string > `[`new_children`](#structmetal_1_1gdb_1_1mi2_1_1varobj__update_1a2fb11e9d8aabe12f86d9b04ecaa74e4b) 

# struct `metal::gdb::mi2::watchpoint` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1watchpoint_1ab8fef92cf76c335b57660ff0cd83cf19) | 
`public std::string `[`exp`](#structmetal_1_1gdb_1_1mi2_1_1watchpoint_1af58ae8b1bc6195c61af323f5d9d6a81a) | 

## Members

#### `public int `[`number`](#structmetal_1_1gdb_1_1mi2_1_1watchpoint_1ab8fef92cf76c335b57660ff0cd83cf19) 

#### `public std::string `[`exp`](#structmetal_1_1gdb_1_1mi2_1_1watchpoint_1af58ae8b1bc6195c61af323f5d9d6a81a) 

# namespace `metal::gdb::mi2::parser` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline unsigned long long `[`my_stoull`](#output_8cpp_1a76fbb486d6430b1c0493c6c844448823)`(const std::string & st)`            | 
`struct `[`metal::gdb::mi2::parser::action`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action) | 
`struct `[`metal::gdb::mi2::parser::action< async_class_rule >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01async__class__rule_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< async_output_type >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01async__output__type_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< char_num >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01char__num_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< connected >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01connected_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< cstring >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01cstring_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< cstring_body >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01cstring__body_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< done >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01done_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< ellipsis >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01ellipsis_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< error >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01error_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< exit >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01exit_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< hex_num >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01hex__num_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< inherited_name >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01inherited__name_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< reference >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01reference_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< running >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01running_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< stream_record_type >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01stream__record__type_01_4) | 
`struct `[`metal::gdb::mi2::parser::action< variable >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1action_3_01variable_01_4) | 
`struct `[`metal::gdb::mi2::parser::anonym_result_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1anonym__result__rule) | 
`struct `[`metal::gdb::mi2::parser::async_class_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1async__class__rule) | 
`struct `[`metal::gdb::mi2::parser::async_output_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1async__output__rule) | 
`struct `[`metal::gdb::mi2::parser::async_output_type`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1async__output__type) | 
`struct `[`metal::gdb::mi2::parser::char_num`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1char__num) | 
`struct `[`metal::gdb::mi2::parser::char_t`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1char__t) | 
`struct `[`metal::gdb::mi2::parser::connected`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1connected) | 
`struct `[`metal::gdb::mi2::parser::control`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control) | 
`struct `[`metal::gdb::mi2::parser::control< member< Rule, Ptr, ptr > >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control_3_01member_3_01_rule_00_01_ptr_00_01ptr_01_4_01_4) | 
`struct `[`metal::gdb::mi2::parser::control< push_back< Rule > >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control_3_01push__back_3_01_rule_01_4_01_4) | 
`struct `[`metal::gdb::mi2::parser::control< token >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control_3_01token_01_4) | 
`struct `[`metal::gdb::mi2::parser::control< unique_ptr< Rule > >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control_3_01unique__ptr_3_01_rule_01_4_01_4) | 
`struct `[`metal::gdb::mi2::parser::control< variant_elem< Rule, Type > >`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1control_3_01variant__elem_3_01_rule_00_01_type_01_4_01_4) | 
`struct `[`metal::gdb::mi2::parser::cstring`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1cstring) | 
`struct `[`metal::gdb::mi2::parser::cstring_body`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1cstring__body) | 
`struct `[`metal::gdb::mi2::parser::cstring_t`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1cstring__t) | 
`struct `[`metal::gdb::mi2::parser::done`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1done) | 
`struct `[`metal::gdb::mi2::parser::ellipsis`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1ellipsis) | 
`struct `[`metal::gdb::mi2::parser::error`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1error) | 
`struct `[`metal::gdb::mi2::parser::exit`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1exit) | 
`struct `[`metal::gdb::mi2::parser::global_offset`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1global__offset) | 
`struct `[`metal::gdb::mi2::parser::hex_num`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1hex__num) | 
`struct `[`metal::gdb::mi2::parser::inherited_name`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1inherited__name) | 
`struct `[`metal::gdb::mi2::parser::list_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1list__rule) | 
`struct `[`metal::gdb::mi2::parser::member`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1member) | 
`struct `[`metal::gdb::mi2::parser::push_back`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1push__back) | 
`struct `[`metal::gdb::mi2::parser::reference`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1reference) | 
`struct `[`metal::gdb::mi2::parser::result_class`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1result__class) | 
`struct `[`metal::gdb::mi2::parser::result_record_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1result__record__rule) | 
`struct `[`metal::gdb::mi2::parser::result_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1result__rule) | 
`struct `[`metal::gdb::mi2::parser::running`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1running) | 
`struct `[`metal::gdb::mi2::parser::stream_output`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1stream__output) | 
`struct `[`metal::gdb::mi2::parser::stream_record_type`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1stream__record__type) | 
`struct `[`metal::gdb::mi2::parser::token`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1token) | 
`struct `[`metal::gdb::mi2::parser::tuple_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1tuple__rule) | 
`struct `[`metal::gdb::mi2::parser::unique_ptr`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1unique__ptr) | 
`struct `[`metal::gdb::mi2::parser::value_ref`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1value__ref) | 
`struct `[`metal::gdb::mi2::parser::value_rule`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1value__rule) | 
`struct `[`metal::gdb::mi2::parser::variable`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1variable) | 
`struct `[`metal::gdb::mi2::parser::variant_elem`](#structmetal_1_1gdb_1_1mi2_1_1parser_1_1variant__elem) | 

## Members

#### `public inline unsigned long long `[`my_stoull`](#output_8cpp_1a76fbb486d6430b1c0493c6c844448823)`(const std::string & st)` 

# struct `metal::gdb::mi2::parser::action` 

```
struct metal::gdb::mi2::parser::action
  : public pegtl::nothing< Rule >
  : public pegtl::nothing< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< async_class_rule >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< async_output_type >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< char_num >` 

```
struct metal::gdb::mi2::parser::action< char_num >
  : public pegtl::normal< char_num >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< connected >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< cstring >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< cstring_body >` 

```
struct metal::gdb::mi2::parser::action< cstring_body >
  : public pegtl::normal< cstring_body >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< done >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< ellipsis >` 

```
struct metal::gdb::mi2::parser::action< ellipsis >
  : public pegtl::normal< ellipsis >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< error >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< exit >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< hex_num >` 

```
struct metal::gdb::mi2::parser::action< hex_num >
  : public pegtl::normal< hex_num >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< inherited_name >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< reference >` 

```
struct metal::gdb::mi2::parser::action< reference >
  : public pegtl::normal< hex_num >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< running >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< stream_record_type >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::action< variable >` 

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::anonym_result_rule` 

```
struct metal::gdb::mi2::parser::anonym_result_rule
  : public pegtl::seq< member< inherited_name, decltype(&result::variable), &result::variable >, member< unique_ptr< value_rule >, decltype(&result::value_p),&result::value_p > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::async_class_rule` 

```
struct metal::gdb::mi2::parser::async_class_rule
  : public pegtl::plus< pegtl::ranges< 'A', 'Z', 'a', 'z', '0', '9', '-'> >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::async_output_rule` 

```
struct metal::gdb::mi2::parser::async_output_rule
  : public pegtl::seq< member< async_output_type, decltype(&async_output::type), &async_output::type >, member< async_class_rule, decltype(&async_output::class_), &async_output::class_ >, member< pegtl::star< pegtl::one<','>, push_back< result_rule > >, decltype(&async_output::results), &async_output::results >, pegtl::opt< pegtl::one<'\r'> >, pegtl::eof >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::async_output_type` 

```
struct metal::gdb::mi2::parser::async_output_type
  : public pegtl::one<' *', '+', '='>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::char_num` 

```
struct metal::gdb::mi2::parser::char_num
  : public pegtl::seq< pegtl::opt< pegtl::one<'-'> >, pegtl::plus< pegtl::digit > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::char_t` 

```
struct metal::gdb::mi2::parser::char_t
  : public pegtl::seq< char_num, pegtl::star< pegtl::one<' '> >, pegtl::one<'\''>, pegtl::rep_max< 5, pegtl::sor< pegtl::string<'\\', '\''>, pegtl::minus< pegtl::any, pegtl::one<'\''> > > >, pegtl::one<'\''> >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::connected` 

```
struct metal::gdb::mi2::parser::connected
  : public pegtl::string< 'c', 'o', 'n', 'n', 'e', 'c', 't', 'e', 'd'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control` 

```
struct metal::gdb::mi2::parser::control
  : public pegtl::normal< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control< member< Rule, Ptr, ptr > >` 

```
struct metal::gdb::mi2::parser::control< member< Rule, Ptr, ptr > >
  : public pegtl::normal< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control< push_back< Rule > >` 

```
struct metal::gdb::mi2::parser::control< push_back< Rule > >
  : public pegtl::normal< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control< token >` 

```
struct metal::gdb::mi2::parser::control< token >
  : public pegtl::normal< token >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control< unique_ptr< Rule > >` 

```
struct metal::gdb::mi2::parser::control< unique_ptr< Rule > >
  : public pegtl::normal< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::control< variant_elem< Rule, Type > >` 

```
struct metal::gdb::mi2::parser::control< variant_elem< Rule, Type > >
  : public pegtl::normal< Rule >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::cstring` 

```
struct metal::gdb::mi2::parser::cstring
  : public seq< pegtl::one<'"'>, pegtl::star<pegtl::sor<pegtl::string<'\, '"'>, pegtl::not_one<'"'> > >, pegtl::one<'"'> >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::cstring_body` 

```
struct metal::gdb::mi2::parser::cstring_body
  : public star< pegtl::sor< pegtl::string<'\\', '"'>, pegtl::minus<pegtl::any, pegtl::one<'"'> > > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::cstring_t` 

```
struct metal::gdb::mi2::parser::cstring_t
  : public pegtl::seq< pegtl::one<'"'>, cstring_body, pegtl::one<'"'>, pegtl::opt< ellipsis > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::done` 

```
struct metal::gdb::mi2::parser::done
  : public pegtl::string< 'd', 'o', 'n', 'e'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::ellipsis` 

```
struct metal::gdb::mi2::parser::ellipsis
  : public pegtl::string<'.', '.', '.'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::error` 

```
struct metal::gdb::mi2::parser::error
  : public pegtl::string< 'e', 'r', 'r', 'o', 'r'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::exit` 

```
struct metal::gdb::mi2::parser::exit
  : public pegtl::string< 'e', 'x', 'i', 't'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::global_offset` 

```
struct metal::gdb::mi2::parser::global_offset
  : public one<'>'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::hex_num` 

```
struct metal::gdb::mi2::parser::hex_num
  : public pegtl::seq< pegtl::string< '0', 'x'>, pegtl::plus< pegtl::xdigit > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::inherited_name` 

```
struct metal::gdb::mi2::parser::inherited_name
  : public success
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::list_rule` 

```
struct metal::gdb::mi2::parser::list_rule
  : public pegtl::sor< pegtl::string<'[', ']'>, pegtl::seq< pegtl::one<'['>, variant_elem< pegtl::list< push_back< result_rule >, pegtl::one<','> >, std::vector< result > >, pegtl::one<']'> >, pegtl::seq< pegtl::one<'['>, variant_elem< pegtl::list< push_back< value_rule >, pegtl::one<','> >, std::vector< value > >, pegtl::one<']'> > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::member` 

```
struct metal::gdb::mi2::parser::member
  : public Rule
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::push_back` 

```
struct metal::gdb::mi2::parser::push_back
  : public Rule
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::reference` 

```
struct metal::gdb::mi2::parser::reference
  : public pegtl::seq< pegtl::string<'@', '0', 'x'>, pegtl::plus< pegtl::xdigit > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::result_class` 

```
struct metal::gdb::mi2::parser::result_class
  : public pegtl::sor< done, running, connected, error, exit >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::result_record_rule` 

```
struct metal::gdb::mi2::parser::result_record_rule
  : public pegtl::seq< pegtl::one<'^'>, member< result_class, decltype(&result_output::class_), &result_output::class_ >, member< pegtl::star< pegtl::one<','>, pegtl::seq< push_back< result_rule >, pegtl::star< pegtl::one<','>, push_back< anonym_result_rule > > > >, decltype(&result_output::results), &result_output::results >, pegtl::opt< pegtl::one<'\r'> >, pegtl::eof >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::result_rule` 

```
struct metal::gdb::mi2::parser::result_rule
  : public pegtl::seq< member< variable, decltype(&result::variable), &result::variable >, pegtl::one<'='>, member< unique_ptr< value_rule >, decltype(&result::value_p), &result::value_p > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::running` 

```
struct metal::gdb::mi2::parser::running
  : public pegtl::string< 'r', 'u', 'n', 'n', 'i', 'n', 'g'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::stream_output` 

```
struct metal::gdb::mi2::parser::stream_output
  : public pegtl::seq< member< stream_record_type, decltype(&stream_record::type), &stream_record::type >, member< cstring, decltype(&stream_record::content), &stream_record::content >, pegtl::opt< pegtl::one<'\r'>, pegtl::eof > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::stream_record_type` 

```
struct metal::gdb::mi2::parser::stream_record_type
  : public pegtl::one<'~', '@', '&'>
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::token` 

```
struct metal::gdb::mi2::parser::token
  : public pegtl::plus< pegtl::digit >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::tuple_rule` 

```
struct metal::gdb::mi2::parser::tuple_rule
  : public pegtl::seq< pegtl::one<'{'>, pegtl::list< push_back< result_rule >, pegtl::one<','> >, pegtl::one<'}'> >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::unique_ptr` 

```
struct metal::gdb::mi2::parser::unique_ptr
  : public Rule
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::value_ref` 

```
struct metal::gdb::mi2::parser::value_ref
  : public pegtl::seq< hex_num, pegtl::opt< pegtl::seq< pegtl::one<' '>, global_offset > >, pegtl::opt< pegtl::seq< pegtl::one<' '>, cstring_t > > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::value_rule` 

```
struct metal::gdb::mi2::parser::value_rule
  : public pegtl::sor< variant_elem< cstring, std::string >, variant_elem< tuple_rule, tuple >, variant_elem< list_rule, list > >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::variable` 

```
struct metal::gdb::mi2::parser::variable
  : public pegtl::plus< pegtl::not_one<'='> >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `metal::gdb::mi2::parser::variant_elem` 

```
struct metal::gdb::mi2::parser::variant_elem
  : public Rule
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

Generated by [Moxygen](https://sourcey.com/moxygen)