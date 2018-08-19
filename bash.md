```bash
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
ncdump data.nc > dump
egrep -n -A1 '=|:|;' dump  >struct

