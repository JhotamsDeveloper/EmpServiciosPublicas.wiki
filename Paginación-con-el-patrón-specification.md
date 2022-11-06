El patrón specification nos permite definir el criterio que queremos que cumpla un objeto, o un conjunto de objetos, independientemente de cómo estén éstos construidos y del mecanismo que se utilice para obtenerlos.

![image](https://user-images.githubusercontent.com/49702007/200197840-57ffc89d-60ca-4607-b5aa-7d0622c2f83f.png)

# Configuraciones a nivel de aplication
A este nivel se debe de configurar los siguientes archivos genéricos en el directorio Specifications

### ISpecification
>````
>    public interface ISpecification<T>
>    {
>        Expression<Func<T, bool>> Criteria { get; }
>        List<Expression<Func<T, object>>> Includes { get; }
>        Expression<Func<T, object>> OrderBy { get; }
>        Expression<Func<T, object>> OrderByDesc { get; }
>        int Take { get; }
>        int Skip { get; }
>        bool IsPagingEnable { get; }
>    }
>````

### BaseSpecification
>````
>public class BaseSpecification<T> : ISpecification<T>
>    {
>        public BaseSpecification(Expression<Func<T, bool>> criteria)
>        {
>            Criteria = criteria;
>        }
>        public Expression<Func<T, bool>> Criteria { get; }
>
>        public List<Expression<Func<T, object>>> Includes { get; } = new List<Expression<Func<T, object>>>();
>
>        public Expression<Func<T, object>> OrderBy { get; private set; }
>
>        public Expression<Func<T, object>> OrderByDesc { get; private set; }
>
>        public int Take { get; private set; }
>
>        public int Skip { get; private set; }
>
>        public bool IsPagingEnable { get; private set; }
>
>
>        protected void AddInclude(Expression<Func<T, object>> includeExpression)
>        {
>            Includes.Add(includeExpression);
>        }
>
>        protected void AddOrderBy(Expression<Func<T, object>> orderByExpression)
>        {
>            OrderBy = orderByExpression;
>        }
>
>        protected void AddOrderByDesc(Expression<Func<T, object>> orderByExpression)
>        {
>            OrderByDesc = orderByExpression;
>        }
>
>        protected void ApplyPaging(int skip, int take)
>        {
>            Skip = skip;
>            Take = take;
>            IsPagingEnable = true;
>        }
>
>    }
>
>````

### SpecificationParams
>````
>    public abstract class SpecificationParams
>    {
>        private const int maxPageSize = 50;
>        private int pageSize = 3;
>        
>        public string? Sort { get; set; }
>        public string? Search { get; set; }
>        public int PageIndex { get; set; } = 1;
>
>
>        public int PageSize { 
>            get => pageSize; 
>            set => pageSize = (value > maxPageSize) ? maxPageSize : value; 
>        }
>
>    }
>````