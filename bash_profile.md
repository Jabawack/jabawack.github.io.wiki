## Apply some colors to the ls command
```
# ls alias
alias ls='ls -GFh'

# ls color coding
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
```

## Customize PROMT
```
# setup PROMPT_COMMAND, which gets run before each prompt is printed
# save the return code for later use in my prompt
# this needs to be at the start of the command, so it needs to be last
# in the list
PROMPT_COMMAND="RET=$?;${PROMPT_COMMAND}"
export PROMPT_COMMAND

git_branch() {
        git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/[\1]/'
}
status_color() {
        [[ -n $(git status --porcelain=v2 2>/dev/null) ]] && echo 31 || echo 30
}

## simple PROMPT
#export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h\[\033[m\]:\[\033[33;1m\]\w \n\[\033[\$(status_color)m\]\$(git_branch) \[\033[m\]\$ "

# setup my PROMPT
if [[ -n "$PS1" ]] ; then
  # setup some useful colors
  export RED="\[\033[0;31m\]"
  export CYAN1="\[\033[1;36m\]"
  export CYAN="\[\033[36m\]"
  export BLUE="\[\033[1;34m\]"
  export NO_COLOR="\[\033[0m\]"

  # generate fields that aren't going to change, so they can be set once
  export YEAR=`date +%Y`

  # Choose a color based on whether the last command succeeded or not
  PS1='$([[ ${?:-0} -eq 0 ]] && echo "\033[0;32m" || echo "\033[0;31m")'

  # add the time, date, user@host and full path
  PS1="$PS1[\t \d $YEAR] $CYAN\u$NO_COLOR@$NO_COLOR$BLUE${HOSTNAME}$NO_COLOR:\[\033[33;1m\]\w"

  # add the history number, basename, the git branch and the $ symbol
  PS1="$PS1\n$RED\! $CYAN1\W \[\033[\$(status_color)m\]\$(git_branch) $NO_COLOR\$ "

  export PS1
fi
```

* PS1: the current prompt setting is stored in a shell variable called PS1
* \u: Display the current username
* \h: Display the hostname
* \w: Print the full path
* \W: Print the base of the current working directory

```
\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h\[\033[m\]:\[\033[33;1m\]\w
```
* \[\033[36m\]\u - username with cyan
* \[\033[m\]@ - @ with no color
* \[\033[32m\]\h - hostname with green
* \[\033[m\]: - : with no color
* \[\033[33;1m\]\w - full path with yellow


### Color Scheme
* \e[ == \[\033[ : Start color scheme
* x;y : Color pair to use (x;y)
* m : Stop color scheme

```
export COLOR_NC='\e[0m' # (No Color, = '\e[m') 
export COLOR_WHITE='\e[1;37m'
export COLOR_BLACK='\e[0;30m'
export COLOR_BLUE='\e[0;34m'
export COLOR_LIGHT_BLUE='\e[1;34m'
export COLOR_GREEN='\e[0;32m'
export COLOR_LIGHT_GREEN='\e[1;32m'
export COLOR_CYAN='\e[0;36m'
export COLOR_LIGHT_CYAN='\e[1;36m'
export COLOR_RED='\e[0;31m'
export COLOR_LIGHT_RED='\e[1;31m'
export COLOR_PURPLE='\e[0;35m'
export COLOR_LIGHT_PURPLE='\e[1;35m'
export COLOR_BROWN='\e[0;33m'
export COLOR_YELLOW='\e[1;33m'
export COLOR_GRAY='\e[0;30m'

\[\033[36m\] => \[ + \033[36m + \] = \[ + \e[36m + \]
```

https://www.cyberciti.biz/faq/bash-shell-change-the-color-of-my-shell-prompt-under-linux-or-unix/