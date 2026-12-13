# Lab3 실습 Makefile - "(5.2)thread_demo.c" 처럼 앞에 (번호)가 붙은 파일명도 처리한다.
# 실행 파일 이름은 번호를 뺀 이름이다. 예) (5.2)thread_demo.c -> ./thread_demo
# C 프로그램은 gcc, Qt(C++) 프로그램은 g++ 과 pkg-config 로 컴파일한다.
CC      = gcc
CXX     = g++
CFLAGS  = -Wall -Wextra -O2
CXXFLAGS = -std=c++17 -Wall -Wextra -O2 -fPIC

all: c qt

c:
	@for f in *.c; do \
	  n="$${f#*)}"; n="$${n%.c}"; \
	  case "$$n" in \
	    thread_demo|bounded_buffer|alternate) libs="-pthread" ;; \
	    *) libs="" ;; \
	  esac; \
	  echo "$(CC) $(CFLAGS) -o $$n $$f $$libs"; \
	  $(CC) $(CFLAGS) -o "$$n" "$$f" $$libs || exit 1; \
	done

qt:
	@for f in *.cpp; do \
	  n="$${f#*)}"; n="$${n%.cpp}"; \
	  echo "$(CXX) $(CXXFLAGS) -o $$n $$f \$$(pkg-config --cflags --libs Qt5Widgets)"; \
	  $(CXX) $(CXXFLAGS) -o "$$n" "$$f" $$(pkg-config --cflags --libs Qt5Widgets) || exit 1; \
	done

clean:
	@for f in *.c *.cpp; do n="$${f#*)}"; n="$${n%.*}"; rm -f "$$n"; done

.PHONY: all c qt clean
