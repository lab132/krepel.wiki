_Note: Code samples on this page do not represent any valid code present in the project's sources, it is all made up._

# Project Structure

## Directories

~~~
+- code                // contains all source code
  +- app               // some project
    +- PCH.h           // precompiled header file
    +- something.h     // header file
    +- implementation  // contains implementation details
      +- something.cpp // the main translation unit including something.h
  +- engine            // another project
    +- ...             // more files...
+- docs                // contains misc documents, documentation, ideas, etc.
  +- readme.txt        // simple read-me
+- ???
~~~

# Namespaces

The Krepel Namespace is called `kr`. This is the main, global namespace and all code should reside in there.
~~~{.cpp}
int main(int argc, const char *argv[])
{
    kr::String message("Hello world.");
    KR_assert(message.GetData() != nullptr, "...");
    kr::Log("Message: %s, %d", message.GetData(), KR_COMPILETIME_MIN(1, 2));
    return 0;
}
~~~
Other namespaces may only be defined within the `kr` namespace:
~~~{.cpp}
// Good:
namespace kr {
  namespace internal {
    struct ScopeExit { /* ... */ }; // some code that is not supposed to be used directly by the user.
  }
}
// Bad:
namespace kr {}
namespace internal {} // Should be inside `kr`
~~~

# Preprocessor

**ALL** preprocessor #defines, _with no exceptions_, are given the prefix `KR_` and are continued with camelCase (not PascalCase).

~~~{.cpp}
#define KR_emptyPublicConstructor(TheTypeName) public: TheTypeName() {}
#define KR_versionMajor 0
#define KR_versionMinor 1
~~~