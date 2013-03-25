function capchaField($label = "", $add = '') {
        $add = $this->retornarAddArray($add, "add, class, labelclass, precontrol, poscontrol, divcontrolsclass, spanclass, maxlength, type");

        if (!$label) {
            $label = "Letras de segurança";
        }

        $name = "capchaField";

        $s = $this->FieldIn();
        $s .= "\n\t\t<label class='control-label {$add['labelclass']}' for='$name'>$label: </label>";
        $validateString = $this->retornarValidate(1);
        $s .= "\n\t\t<div class='controls {$add['divcontrolsclass']}'>{$add['precontrol']}";
        $s .= "\n\t\t\t<input type='text' id='$name' name='$name' class='$validateString {$add['class']}' placeholder='$label' {$add['add']} {$add['maxlength']}  /> ";
        $s .= "\n\t\t\t<br /><img src='/jquerycms/lib/autoform2/capcha/captcha.php?l=150&a=50&tf=20&ql=5' alt='$name'>";
        $s .= "{$add['poscontrol']}\n\t\t";
        $s .= "</div>";
        $s .= $this->FieldOut();
        $this->formOut .= $s;
    }

    public static function capchaValidate() {
        if (!isset($_SESSION))
            session_start();

        if (isset($_POST["capchaField"]) && isset($_SESSION["captcha_palavra"])) {
            if (strtoupper($_POST["capchaField"]) == strtoupper($_SESSION["captcha_palavra"]))
                return true;
        }

        return false;
    }