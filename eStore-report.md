1. 추가내용
1-1.<td><a  href="<c:url value="/productDetail/${product.id}" />">    <i class="fa fa-info-circle"></i></a></td>

Products 페이지에서 각각의 Product 정보를 보기 위하여 아이콘을 생성
이 아이콘을 클릭하면 product 마다 가지고있는 id 값을 /productDetail/${product.id} 의 형태로 request가 발생함.

1.2

@RequestMapping("/viewProduct/{productId}") 
public String viewProduct(@PathVariable int productId, Model model)  {       

        return "viewProduct";      이 부분에 코드를 추가 작성
}   


@RequestMapping("/productDetail/{productId}")
   public String productDetail(@PathVariable int productId, Model model) {
      
      Product product = productService.getProductById(productId);
      model.addAttribute("product", product);

      return "productDetail";
   }
/productDetail/${product.id} 의 request를 처리하는 productDetail Method를 productController에 작성한다. 
매개변수로 넘어온 productId에 해당하는 product 객체를 얻어온다. model에 productId에 해당하는 객체를 추가한 후 logical view name 인 productDeatil를 리턴해 productDetail페이지로 이동한다.


1.3

<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
   pageEncoding="UTF-8"%>

<div class="container-wrapper">
   <div class="container">
      <h2>Product Detail</h2>
      <h3>Here is the detail information of the product</h3>
      <div class="row">
         <div class="col-md-6">
            <c:set var="imageFilename"
               value="/resources/images/${product.id}.jpg" />
            <img src="<c:url value="${imageFilename}" />" alt="image"
               style="width: 80%" />

         </div>
         <div class="col-md-6">
            <h3>${product.name}</h3>
            <p>${product.description}</p>
            <p>
               <strong>Manufacturer</strong> : ${product.manufacturer}
            </p>
            <p>
               <strong>Category</strong> : ${product.category}
            </p>
            <p>
               <strong>${product.price} 원</strong>
            </p>
         </div>
      </div>

   </div>
</div>

해당 id값에 매핑되는 값을  EL로 ${product.name} / ${product.description} / ${product.manufacturer} / ${product.category} /${product.price} 표현.


2.실행결과

![](https://github.com/qlqhtlrrl4/eStore/blob/master/src/main/webapp/resources/images/%EC%8B%A4%ED%96%89%EA%B2%B0%EA%B3%BC1.jpg)

![](https://github.com/qlqhtlrrl4/eStore/blob/master/src/main/webapp/resources/images/%EC%8B%A4%ED%96%89%EA%B2%B0%EA%B3%BC2.jpg)

![](https://github.com/qlqhtlrrl4/eStore/blob/master/src/main/webapp/resources/images/%EC%8B%A4%ED%96%89%EA%B2%B0%EA%B3%BC4.jpg)