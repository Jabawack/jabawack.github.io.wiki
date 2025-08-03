```
# ls alias
alias ls='ls -GFh'

# ls color coding
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad


# setup PROMPT_COMMAND, which gets run before each prompt is printed
# save the return code for later use in my prompt
# this needs to be at the start of the command, so it needs to be last
# in the list
PROMPT_COMMAND="RET=$?;${PROMPT_COMMAND}"
export PROMPT_COMMAND

function git_branch() {
        git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/[\1]/'
}

function status_color() {
        [[ -n $(git status --porcelain=v2 2>/dev/null) ]] && echo 9 || echo 7
}
setopt prompt_subst

# setup my PROMPT
if [[ -n "$PROMPT" ]] ; then
  # setup some useful const
  export TIME="%F{2}[%* %D{%a  %b %d %Y}]%f"
  export USER_NAME="%F{45}%n%f"
  export HOST_FULL="%F{12}%M%f"
  export HOST_SHORT="%F{12}%m%f"
  export FULL_PATH="%F{11}%d%f"
  export CURRENT_DIRECTORY="%F{14}%1d%f"
  export STATUS="%F{63}%?%f"
  export NEW_LINE=$'\n'
  export HISTORY=%F{8}"%h[%?]%f"
  #export GIT_BRANCH='%F{$(status_color)}'+'$(git_branch)'+'%f'
  #export GIT_BRANCH="%F{$(status_color)}$(git_branch)%f"

  PROMPT="${TIME} ${USER_NAME}@${HOST_SHORT}:${FULL_PATH}"
  PROMPT+='${NEW_LINE}${HISTORY} ${CURRENT_DIRECTORY} %F{$(status_color)}$(git_branch)%f %# '
  #PROMPT+='${NEW_LINE}${HISTORY} ${CURRENT_DIRECTORY} ${GIT_BRANCH} %# '
fi
```