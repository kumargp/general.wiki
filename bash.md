```bash
shopt -s checkwinsize
export PS1="\[\033[1;34m\]\u@\h:\w$\[\033[0m\] "

#Print ssh
lpstat -a
lp -d <printername> <doc>


function loadSimmodules()
{
        redhat=$(lsb_release -d | grep "Red Hat")
        if [ ! -z "$redhat" ]; then
          export PATH=/usr/share/lmod/lmod/libexec:$PATH
          unset MODULEPATH
          module use /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
          module load gcc/7.3.0-bt47fwr
          module load mpich/3.2.1-niuhmad
          module use /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core/
          module use /opt/scorec/modules
          module load simmetrix/simModeler/6.0-180403
          module load simmetrix-simmodsuite/12.0-180713-6dupwm4
        fi
}





PATH=${PATH:+$PATH}/new/path
autossh -o ExitOnForwardFailure=yes ssh gopan@...

#rsync.. use  --dry-run
rsync  -auv --exclude=.dropbox --exclude=.dropbox.cache ....
function pdf_commands()
{
    echo "combine:  pdftk file1.pdf file2.pdf cat output final.pdf"
        echo "split:    pdftk largepdfile.pdf burst"
        echo "jpg_to_pdf:  convert *.jpg outfile.pdf"
    echo "txt_to_pdf:  enscript my_text_file.txt -o - | ps2pdf\
        - output.pdf"
    echo "#reduce size ..."
        echo "gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 \
        -dPDFSETTINGS=/ebook -dNOPAUSE -dQUIET -dBATCH \
        -sOutputFile=input.pdf output.pdf"
}
function grepf(){
  [[ $# -lt 1 ]] &&  echo 'grep -Inr --color=always "$@" ./ | grep -v ";$" ' && return
  grep -Inr --color=always  "$@" ./ | grep -v "[[:blank:]]*;[[:blank:]]*$"
}
function allprog()
{
    apt-mark showmanual
    echo -e "Also, \n dpkg -l"
    ehco "
    for app in /usr/share/applications/*.desktop ~/.local/share/applications/*.desktop; \
    do app="${app##/*/}"; echo "${app::-8}"; done "
}

#sudo apt-get autoclean
##security update
# sudo apt-get install unattended-upgrades
# sudo dpkg-reconfigure  unattended-upgrades

```

