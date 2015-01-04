#Project Structure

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
The Krepel Namespace is called `kr`
~~~{.cpp}
int main(int argc, const char *argv[])
{
    kr::String message("Hello world.");
    KR_ASSERT(message.GetData() != nullptr, "...");
    kr::Log("Message: %s, %d", message.GetData(), KR_COMPILETIME_MIN(1, 2));
    return 0;
}
