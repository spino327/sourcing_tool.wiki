`#############################################################`
`# BASIC env                                                 #`
`#############################################################`

`echo "Hello Master! this is $SOURCING_TOOL_NAME."`

`#############`
`# BASIC STUFF`
`#############`
`export PATH=$HOME/bin:$PATH # to run programs that I set at ~/bin`

`#############`
`# USER STUFF`
`#############`
`# Colors`
`export CLICOLOR=1`

`# brew.sh `
`export PATH=`brew --repository`/../sbin:$PATH`
`# using python from brew.sh`
`export PATH="/usr/local/opt/python/libexec/bin:$PATH"`

`# bash`
`if [ -f $(brew --prefix)/etc/bash_completion ]; then`
    `. $(brew --prefix)/etc/bash_completion`
`fi`

`# Servers`
`export SOME=192.168.1.20`
