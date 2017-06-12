#String

##Description

This repository is made to host string header file so as to bring String functionality to C++. The files hosted here are coded in the Turbo C++ IDE so might be incompatible with the new standards. It is specifically useful for the programming beginners who might stumble because of the lack of a String datatype in the older versions of C++.

##Installation

Nothing is required to be installed. The file can be directly downloaded pasted in the right directory and used. The .CPP file is the program with a main function and you can use it to test the program and see how the program works. The .H file is for direct use and you can paste it in the BIN directory of the Turbo C++ folder and use it. **Be aware not to paste it in the INCLUDE or any other folder as it can replace the existing STRING.H header file which is installed by default.**

##Usage

The header file once pasted in the BIN directory of the Turbo C++ can be included in the main program by writing the statement:

    #include"STRING.H"

The header files already includes the IOSTREAM.H and STDIO.H header files. You may not reinclude it in the main program.

Once included in the main program, you can declare variables of String datatype:

    String s1, s2, s3;

After declaration you can initialize it in several ways:

    s1 = "Hello World";       //Directly assigning a value
    s2 = 'H';
    s1.initialize("Hello World");

Note that the initialize method can accept char* and char datatypes.

The input the string these ways are preffered:

    s3.input();               //For taking input
    cin>>s3;                  //For taking input

Note that the string input will contain all blank spaces before and after the string.

To output or display the initialized string you can use one of two ways:

    cout<<s1;
    s1.output();

To assign a string variable the value of an another string variable a direct = sign can be used:

    String s1, s2;
    s1 = "Hello World";
    s2 = s1;                  //Will assign the value of s1 to s2

To concat a direct + sign can be used:

    String s1, s2;
    s1 = "Hello World";
    s2 = s1 + s1;             //Will concat the values of s1 two times and then assign the value to s2
    cout<<s2;                 //Output will be "Hello WorldHello World"

To store the multiplication of a string you can use the * sign:

    String s1;
    s1 = "Hello World";
    s1 = s1*4;
    cout<<s1;                 //Output will be "Hello WorldHello WorldHello WorldHello World"

You can get the length of the String:

    String s1;
    s1 = "Hello World";
    cout<<s1.length();        //Will give the output 11

You can replace a part of the String with a character or a string:

    String s1;
    s1 = "Hello World";
    s1.replace("ell","ELL");
    cout<<s1;                 //Output will be "HELLo World"

You can count the number of instances of a character or s string:

    String s1, s2;
    s1 = "Hello World";
    s2 = "Hello";
    cout<<s1.instance('H');
    cout<<s1.instance("He");
    cout<<s1.instance(s2);
