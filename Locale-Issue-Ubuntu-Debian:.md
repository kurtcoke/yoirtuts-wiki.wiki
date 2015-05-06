Locale Issue Ubuntu/Debian:

Sometimes when installing packages you might get this warning:
<pre>

perl: warning: Setting locale failed.
perl: warning: Please check that your locale settings:
	LANGUAGE = (unset),
	LC_ALL = "",
	LC_MONETARY = "it_IT.UTF-8",
	LC_NUMERIC = "it_IT.UTF-8",
	LC_MESSAGES = "it_IT.UTF-8",
	LC_COLLATE = "it_IT.UTF-8",
	LC_CTYPE = "it_IT.UTF-8",
	LC_TIME = "it_IT.UTF-8",
	LANG = "en_US.UTF-8"
    are supported and installed on your system.
perl: warning: Falling back to the standard locale ("C").

</pre>

Put this in your ~/.bashrc

<pre>
export LANGUAGE=en_US.UTF-8
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
</pre>

And run:
<pre>
$ source ~/.bashrc
</pre>


Then run these two commands:
<pre>

$ sudo locale-gen en_US.UTF-8
Generating locales...
  en_US.UTF-8... up-to-date

$ sudo dpkg-reconfigure locales

Generating locales...
  en_AG.UTF-8... done
  en_AU.UTF-8... done
  en_BW.UTF-8... done
  en_CA.UTF-8... done
  en_DK.UTF-8... done
  en_GB.UTF-8... done
  en_HK.UTF-8... done
  en_IE.UTF-8... done
  en_IN.UTF-8... done
  en_NG.UTF-8... done
  en_NZ.UTF-8... done
  en_PH.UTF-8... done
  en_SG.UTF-8... done
  en_US.UTF-8... up-to-date
  en_ZA.UTF-8... done
  en_ZM.UTF-8... done
  en_ZW.UTF-8... done
Generation complete.

</pre>

Your problem should now be solved.

See these two links for more info:

*[https://www.thomas-krenn.com/en/wiki/Perl_warning_Setting_locale_failed_in_Debian Perl Warning Setting Locale Failed in Debian]
*[https://www.thomas-krenn.com/en/wiki/Configure_Locales_in_Ubuntu Configuring Locales in Ubuntu]
