### getResumo
```
public function getResumo() {
	if ($this->objSeo()->getDescricao()) {
		return $this->objSeo()->getDescricao();
	}

	$s = strip_tags($this->getDescricao());
	if (strlen($s) > 255) {
		return substr($s, 0, 254) . "...";
	}

	return $s;
}
```