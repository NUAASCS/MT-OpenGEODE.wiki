# Modeling principles
During using OpenGEODE to model functionality and generating Ada code. We find some modeling principles should be followed:

1. The name of variables should not be the same with / similar the type defined in _*.asn_, because the current OpenGEODE is case-sensitive, but at the Ada level, the target code is case-insensitive. For instance, you can define a declaration _DCL trigger Trigger_ in OpenGEODE, but the generated Ada code (_trigger : aliased Trigger_) will show a syntax error! 

2. Start, stop state...

3. If you define some output signals from your process to ENV, you should use the output symbol within the process, otherwise, the output is useless, the generated Ada code also doesn't contain the output.