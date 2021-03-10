# MDRT Unit Testing

It is advisable to write some simple unit tests for functions or classes that are used throughout the code base, but may be used with too many varied inputs to ensure proper behavior from normal testing done during development.

## Matlab's Unit Test Framework

Leverage the existing unit test framework from Matlab. 

Documentation and a brief [video introduction](https://www.mathworks.com/videos/matlab-unit-testing-framework-74975.html) are available from The MathWorks.

# MDRT Implementation 

Unit tests classes, example data, and other related items are found in the `UnitTest/` folder

## Implementation

Create a unit test classdef in the `UnitTests` folder. In this example, we are testing the FD data file name generator.

```matlab
classdef FileNameTests < matlab.unittest.TestCase

    properties
    end
    
    methods (Test)
        function testDataFileNameGenerator(testCase)
            fd = newFD;
            fd.ID = '1016';
            fd.Type = 'FM';
            fd.System = 'RP1';
            fd.FullString = 'RP1 FM-1016 Coriolis Meter  Mon';
            fd.isValve = false;

            fd.ts = timeseries;
            fd.ts.Name = 'RP1 FM-1016 Coriolis Meter  Mon';
            fd.ts.Time = datenum('January 1 2020'):1/24:datenum('January 2 2020');
            fd.ts.Data = 100 * rand(size(fd.ts.Time));

            actSolution = makeFileNameForFD(fd);
            expSolution = '1016 RP1 FM-1016 Coriolis Meter Mon';

            testCase.verifyEqual(actSolution, expSolution);
        end
    end     
end
```

In this case, `testCase.verifyEqual` is one of the checks supported by the unit test framework. 


## Run an MDRT Unit Test

Instantiate an instance of your test case class.

>  `>> myTest = FileNameTests;`

Run the test by calling the run method on your test class instance. 

> `results = run(myTest)` or `results = myTest.run`

The unit test framework will execute the test cases you defined and print a summary to the Matlab command window.

``` Matlab 
Running FileNameTests
.
Done FileNameTests
__________


results = 

  TestResult with properties:

          Name: 'FileNameTests/testDataFileNameGenerator'
        Passed: 1
        Failed: 0
    Incomplete: 0
      Duration: 0.2747

Totals:
   1 Passed, 0 Failed, 0 Incomplete.
   0.27465 seconds testing time.
```





# TestCase scenarios supported by Matlab's Unit Test Framework

```
Methods for class matlab.unittest.TestCase:

TestCase                       fatalAssertClass               
addTeardown                    fatalAssertEmpty               
applyFixture                   fatalAssertEqual               
assertClass                    fatalAssertError               
assertEmpty                    fatalAssertFail                
assertEqual                    fatalAssertFalse               
assertError                    fatalAssertGreaterThan         
assertFail                     fatalAssertGreaterThanOrEqual  
assertFalse                    fatalAssertInstanceOf          
assertGreaterThan              fatalAssertLength              
assertGreaterThanOrEqual       fatalAssertLessThan            
assertInstanceOf               fatalAssertLessThanOrEqual     
assertLength                   fatalAssertMatches             
assertLessThan                 fatalAssertNotEmpty            
assertLessThanOrEqual          fatalAssertNotEqual            
assertMatches                  fatalAssertNotSameHandle       
assertNotEmpty                 fatalAssertNumElements         
assertNotEqual                 fatalAssertReturnsTrue         
assertNotSameHandle            fatalAssertSameHandle          
assertNumElements              fatalAssertSize                
assertReturnsTrue              fatalAssertSubstring           
assertSameHandle               fatalAssertThat                
assertSize                     fatalAssertTrue                
assertSubstring                fatalAssertWarning             
assertThat                     fatalAssertWarningFree         
assertTrue                     getSharedTestFixtures          
assertWarning                  log                            
assertWarningFree              run                            
assumeClass                    verifyClass                    
assumeEmpty                    verifyEmpty                    
assumeEqual                    verifyEqual                    
assumeError                    verifyError                    
assumeFail                     verifyFail                     
assumeFalse                    verifyFalse                    
assumeGreaterThan              verifyGreaterThan              
assumeGreaterThanOrEqual       verifyGreaterThanOrEqual       
assumeInstanceOf               verifyInstanceOf               
assumeLength                   verifyLength                   
assumeLessThan                 verifyLessThan                 
assumeLessThanOrEqual          verifyLessThanOrEqual          
assumeMatches                  verifyMatches                  
assumeNotEmpty                 verifyNotEmpty                 
assumeNotEqual                 verifyNotEqual                 
assumeNotSameHandle            verifyNotSameHandle            
assumeNumElements              verifyNumElements              
assumeReturnsTrue              verifyReturnsTrue              
assumeSameHandle               verifySameHandle               
assumeSize                     verifySize                     
assumeSubstring                verifySubstring                
assumeThat                     verifyThat                     
assumeTrue                     verifyTrue                     
assumeWarning                  verifyWarning                  
assumeWarningFree              verifyWarningFree              
```
