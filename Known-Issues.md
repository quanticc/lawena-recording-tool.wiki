* If you have your own class configs with ``bind`` command in them, you can lose some of the lawena's own keybindings, because class configs get recorded into the ``.dem`` files. Just check out ``recbindings.cfg`` and execute the equivalent console command.

* Selecting your own files ending in ``*.cfg`` to load into TF2 can cause loss of recording quality and lawena's keybindings.

* Some keybindings might be missing, an alternative is to type ``startrecording`` into the console, otherwise check out you're not playing a demo that rebinds some keys and if it does, edit ``recbindings.cfg`` inside lawena ``cfg`` folder accordingly to solve it.

* Custom HUDs can trigger a "Failed to restore files" due to Windows locking a custom font file. In case your custom files somehow get misplaced and disappear upon restoring, there are backup archives of your custom files in your ``tf`` folder named lawena-user._timestamp_.bak.zip.

* Choosing a movie/recording folder with special characters like brackets, exclamation points or accents might confuse Source Recorder and Lawena itself and not save any frames. Use simpler path names.