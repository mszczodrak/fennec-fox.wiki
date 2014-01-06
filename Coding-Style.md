Fennec Fox does not force any specific coding style. 

However, the existing code follows [TinyOS Coding and Naming Recommendations](http://www.tinyos.net/tinyos-2.1.0/doc/html/tep3.html) with the exception to code indentation. 

For indentation the code follows [Linux Coding Style](https://www.kernel.org/doc/Documentation/CodingStyle) with TAB (8 characters).

Then we add the following indentation exception: 

**NesC _configuration_, _module_, _generic_, and _implementation_ keywords do not increase indentation.**

That means, for nesC configurations the following style is used:

```
configuration <configuration_name>C {
provides interface <interface_name>;

...
}

implementation {
components <configuration_name>P;
<interface_name> = <configuration_name>P;

...

}
```

and for nesC modules, the following style is used:

```
module < module_name>C {
provides interface < interface_name>;

...
}

implementation {

command error_t ... {
        ...
        return SUCCESS;
}
...

event ... {
        ...
}

}
```