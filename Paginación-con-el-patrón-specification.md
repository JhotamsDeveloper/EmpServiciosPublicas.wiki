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

# Configuración de paginación a nivel de entidad
Para esta documentación vamos a tomar de ejemplo la entidad de POST

![image](https://user-images.githubusercontent.com/49702007/200198278-5f9c316e-ac45-4a3c-bb25-6a1131322c80.png)

### PostForCountingSpecification
>````
>    public class PostForCountingSpecification : BaseSpecification<Post>
>    {
>        public PostForCountingSpecification(PostPaginationSettingsParams settingsParams)
>            : base(
>                    x => string.IsNullOrEmpty(settingsParams.Search) ||
>                    x.Title!.Contains(settingsParams.Search)
>                  )
>        {
>
>        }
>    }
>
>````

### PostPaginationSettingsParams
>````
>    public class PostPaginationSettingsParams : SpecificationParams
>    {
>    }
>````

### PostSpecification
>````
> public class PostSpecification : BaseSpecification<Post>
>    {
>        public PostSpecification(PostPaginationSettingsParams settingsParams) :
>            base(
>                    x => string.IsNullOrEmpty(settingsParams.Search) ||
>                    x.Title!.Contains(settingsParams.Search)
>                )
>        {
>            ApplyPaging(settingsParams.PageSize * (settingsParams.PageIndex - 1), settingsParams.PageSize);
>
>            if (!string.IsNullOrEmpty(settingsParams.Sort))
>            {
>                switch (settingsParams.Sort)
>                {
>                    case "titleAsc":
>                        AddOrderBy(x => x.Title!);
>                        break;
>
>                    case "titleDesc":
>                        AddOrderByDesc(x => x.Title!);
>                        break;
>
>                    case "categoryIdAsc":
>                        AddOrderBy(x => x.CategoryId);
>                        break;
>
>                    case "categoryIdDesc":
>                        AddOrderByDesc(x => x.CategoryId!);
>                        break;
>
>                    default:
>                        AddOrderBy(x => x.Title!);
>                        break;
>                }
>            }
>        }
>    }
>````

# Configuraciones a nivel de features

![image](https://user-images.githubusercontent.com/49702007/200198752-e38eb24f-8558-4431-9d6c-03977a29f5f7.png)

### PostVm
>````
>    public class PostVm
>    {
>        public Guid? Id { get; set; }
>        public string? Title { get; set; } 
>        public string? Descrption { get; set; }
>        public Guid? CategoryId { get; set; }
>        public ICollection<Storage>? Storages { get; set; }
>    }
>````

### PaginationPostQuery
>````
>    public class PaginationPostQuery : PaginationBaseQuery, IRequest<PaginationResponse<PostVm>>
>    {
>    }
>
>````

### PaginationPostHandler
>````
> public class PaginationPostHandler : IRequestHandler<PaginationPostQuery, PaginationResponse<PostVm>>
>    {
>        private readonly IUnitOfWork _unitOfWork;
>        private readonly IMapper _mapper;
>
>        public PaginationPostHandler(IUnitOfWork unitOfWork, IMapper mapper)
>        {
>            _unitOfWork = unitOfWork;
>            _mapper = mapper;
>        }
>
>        public async Task<PaginationResponse<PostVm>> Handle(PaginationPostQuery request, CancellationToken cancellationToken)
>        {
>            PostPaginationSettingsParams settingsParams = new()
>            {
>                PageIndex = request.PageIndex,
>                PageSize = request.PageSize,
>                Search = request.Search,
>                Sort = request.Sort,
>                
>            };
>
>            PostSpecification spec = new PostSpecification(settingsParams);
>            IReadOnlyList<Post> posts = await _unitOfWork.Repository<Post>().GetAllWithSpec(spec);
>
>            var sepcCount = new PostForCountingSpecification(settingsParams);
>            var totalPosts = await _unitOfWork.Repository<Post>().CountAsync(sepcCount);
>            var rounded = Math.Ceiling(Convert.ToDecimal(totalPosts) / Convert.ToDecimal(request.PageSize));
>            var totalPages = Convert.ToInt32(rounded);
>
>            var data = _mapper.Map<IReadOnlyList<Post>, IReadOnlyList<PostVm>>(posts);
>            var pagination = new PaginationResponse<PostVm>()
>            {
>                Count = totalPosts,
>                Data = data,
>                PageCount = totalPages,
>                PageIndex = request.PageIndex,
>                PageSize = request.PageSize
>            };
>
>            return pagination;
>        }
>    }
>````