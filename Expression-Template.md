Note: If we adopt mshadow or Eigen, we don't need to write [Expression Template](https://en.wikipedia.org/wiki/Expression_templates) by ourselves.  This article is a tutorial about this concept of Expression Template.

### Proof of Concept: overloaded `=` returns an Expression

```cpp
#include <iostream>

template <typename LHS, typename RHS>
struct Assign {
    Assign(LHS& lhs, const RHS& rhs) : lhs_(lhs), rhs_(rhs) {}
    LHS& lhs_;
    const RHS& rhs_;
};

struct Tensor {
    Tensor(float v) : value_(v) {}
    float value_;

    // Overloaded 'operator=' must be a non-static member function.
    Assign<Tensor, Tensor> operator=(const Tensor& rhs) {
        return Assign<Tensor, Tensor>(*this, rhs);
    }
};

template <typename LHS, typename RHS>
void Eval(const Assign<LHS, RHS>& assign) {
    std::cout << assign.lhs_.value_ << " = " << assign.rhs_.value_;
}

int main() {
    Tensor a(10), b(0);
    Eval(b = a);
}
```