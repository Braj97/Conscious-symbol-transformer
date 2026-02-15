# Conscious-symbol-transformer
Lisp
(defun mirror (lst)
  (append lst (reverse lst)))

(defun shift-char (ch step)
  (code-char (+ (char-code ch) step)))

(defun mutate-symbol (sym step)
  (coerce
   (map 'list (lambda (c) (shift-char c step))
        (coerce sym 'list))
   'string))

(defun recursive-transform (sym depth)
  (if (<= depth 0)
      (list sym)
      (let* ((mutated (mutate-symbol sym depth))
             (combined (mirror (list sym mutated))))
        (append combined
                (recursive-transform mutated (- depth 1)))))))

(defun lisp-consciousness (input depth)
  (let ((result (recursive-transform input depth)))
    (dolist (item result)
      (format t "~A~%" item))))

;; Run this:
(lisp-consciousness "LISP" 4)
# OUTPUT
